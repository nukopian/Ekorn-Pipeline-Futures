# Ekorn::Pipeline::Futures user guide

<!-- stopwords: Ekorn macOS -->

Ekorn::Pipeline::Futures gives you two stages, `in_futures` and
`in_futures_any`. Each one lets a pipeline wait on many slow things at
once, such as web requests, instead of one after another.

You write a small block that starts the work for one value. The stage
runs that block for several values at a time and waits for their
results. It then passes the results on to the rest of the pipeline,
like any other stage.

The rest of your program doesn't change. It still runs one line after
another. Only the stage does the waiting.

This guide is a set of recipes. Each one solves a single problem, and
each one is a complete program: copy it into a file, run it, and it
prints what the guide says it prints. Every recipe is tested that way,
on Linux, macOS and Windows.

## Contents

- [1. First steps](#1-first-steps)

## 1. First steps

### Run three slow look-ups at once

#### The problem

You have a list of names. Looking each one up takes a
second. One after another, three names take three seconds. You'd like
them to take one.

#### You'll need

Ekorn::Pipeline::Futures, Future::AsyncAwait and IO::Async. Install
them from CPAN:

```sh
cpanm Ekorn::Pipeline::Futures Future::AsyncAwait IO::Async
```

#### The program

```perl
use v5.36;
use Future::AsyncAwait;
use IO::Async::Loop;
use Ekorn::Pipeline;
use Ekorn::Pipeline::Futures qw(in_futures);

my $loop = IO::Async::Loop->new;

# This stands in for a slow look-up, such as a web request.
# It waits for one second, then gives its answer.
async sub look_up ($name) {
    await $loop->delay_future(after => 1);
    return "found $name";
}

my $pipeline = Ekorn::Pipeline->new(in_futures(3, \&look_up));

say for $pipeline->(qw(Abba Blur Cream));
# found Abba
# found Blur
# found Cream
```

#### How it works

`use Future::AsyncAwait` gives you `async sub` and `await`. An
`async sub` can stop at an `await` and carry on later, once the thing
it waits for is ready.

`IO::Async::Loop->new` makes an *event loop*. The loop is what keeps
track of everything that's waiting, here the one-second timers.

`look_up` is the work for one name. `$loop->delay_future(after => 1)`
gives something that will be ready in one second, and `await` waits
for it. Calling `look_up` doesn't wait, though. It hands back a
*Future* at once: a promise of the answer to come.

`in_futures(3, \&look_up)` is the stage. For each name, it calls
`look_up` and keeps the Future it gets. The 3 says how many can be
waiting at once. When it can't start any more, the stage runs the loop
until a result is ready.

So all three timers run together, and the whole run takes about one
second, not three.

The results come out in the order the names went in, whichever finishes
first.

#### What can go wrong

`in_futures` isn't exported unless you ask for it. Leave
`qw(in_futures)` off the `use` line, and the program dies when it
reaches the stage:

```perl
use v5.36;
use Ekorn::Pipeline::Futures;    # no qw(in_futures)

eval { in_futures(3, sub ($name) {"found $name"}) };
print $@;    # Undefined subroutine &main::in_futures called at ...
```

The fix is to name each stage you use, as the program above does.

#### Where next

The next recipes show how much time this saves, and
how to choose the number in flight.
