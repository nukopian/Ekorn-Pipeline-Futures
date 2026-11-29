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

These recipes show what the stages do, using timers in place of real
work, so that every one runs anywhere, with no network. A timer that
waits for a second behaves like a request that takes a second.
Chapter 2 swaps them for real web requests.

- [Run three slow look-ups at once](#run-three-slow-look-ups-at-once)
- [See the time it saves](#see-the-time-it-saves)
- [Choose how many run at once](#choose-how-many-run-at-once)
- [Get the results in the order the values came](#get-the-results-in-the-order-the-values-came)
- [Get each result as soon as it's ready](#get-each-result-as-soon-as-its-ready)
- [Name the value, rather than reading `$_` after waiting](#name-the-value-rather-than-reading-_-after-waiting)
- [Skip the wait when you already know the answer](#skip-the-wait-when-you-already-know-the-answer)
- [Use Mojolicious instead of IO::Async](#use-mojolicious-instead-of-ioasync)

### Run three slow look-ups at once

**The problem**

You have a list of names. Looking each one up takes a
second. One after another, three names take three seconds. You'd like
them to take one.

**You'll need**

Ekorn::Pipeline::Futures, Future::AsyncAwait and IO::Async. Install
them from CPAN:

```sh
cpanm Ekorn::Pipeline::Futures Future::AsyncAwait IO::Async
```

**The program**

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

**How it works**

`use Future::AsyncAwait` gives you `async sub` and `await`. An
`async sub` can stop at an `await` and carry on later, once the thing
it waits for is ready.

`IO::Async::Loop->new` makes an *event loop*. The loop is what keeps
track of everything that's waiting, here the one-second timers.

`look_up` is the work for one name. `$loop->delay_future(after => 1)`
gives something that will be ready in one second, and `await` waits
for it. Calling `look_up` doesn't wait, though. It hands back a
*Future* at once: a promise of the answer to come.

`use Ekorn::Pipeline::Futures qw(in_futures)` imports the stage. Both
stages are imported by default, so `qw(in_futures)` isn't needed, but
this guide names what each program uses, so you can see where every
name comes from.

`in_futures(3, \&look_up)` is the stage. For each name, it calls
`look_up` and keeps the Future it gets. The 3 says how many can be
waiting at once. When it can't start any more, the stage runs the loop
until a result is ready.

So all three timers run together, and the whole run takes about one
second, not three.

The results come out in the order the names went in, whichever finishes
first.

**What can go wrong**

Waiting with `sleep` in place of `await` is the easiest mistake to
make. `sleep` stops the whole program, the stage included, so nothing
else can happen while it waits. The look-ups run one after another,
and there's no warning:

```perl
use v5.36;
use Future::AsyncAwait;
use Time::HiRes qw(time);
use Ekorn::Pipeline;
use Ekorn::Pipeline::Futures qw(in_futures);

# A mistake: sleep stops the whole program, so nothing else can run.
async sub look_up ($name) {
    sleep 1;
    return "found $name";
}

my $pipeline = Ekorn::Pipeline->new(in_futures(3, \&look_up));
my $started  = time;
my @found    = $pipeline->(qw(Abba Blur Cream));
printf "%d found in %.0f s\n", scalar @found, time - $started;    # 3 found in 3 s
```

The fix is to wait only with `await`, on something the loop runs: a
timer, a web request, or anything else your loop's libraries give you.
The same goes for any call that waits by itself, such as an ordinary
`LWP::UserAgent` request: it holds up every other look-up.

**Where next**

[See the time it saves](#see-the-time-it-saves) measures the
difference.

### See the time it saves

**The problem**

You'd like to see the difference for yourself: the same look-ups, one
at a time and all at once.

**You'll need**

Ekorn::Pipeline::Futures, Future::AsyncAwait and IO::Async, as before:

```sh
cpanm Ekorn::Pipeline::Futures Future::AsyncAwait IO::Async
```

**The program**

```perl
use v5.36;
use Future::AsyncAwait;
use IO::Async::Loop;
use Time::HiRes qw(time);
use Ekorn::Pipeline;
use Ekorn::Pipeline::Futures qw(in_futures);

my $loop = IO::Async::Loop->new;

# A look-up that takes one second.
async sub look_up ($name) {
    await $loop->delay_future(after => 1);
    return "found $name";
}

my @names = qw(Abba Blur Cream Dido);

for my $at_once (1, 4) {
    my $pipeline = Ekorn::Pipeline->new(in_futures($at_once, \&look_up));
    my $started  = time;
    my @found    = $pipeline->(@names);
    printf "%d at once took %.0f s\n", $at_once, time - $started;
}
# 1 at once took 4 s
# 4 at once took 1 s
```

**How it works**

The program runs the same four look-ups twice. The only difference is
the first argument to `in_futures`.

With 1, the stage starts one look-up and waits for it before starting
the next. That's the same as calling them one after another: four
seconds.

With 4, the stage starts all four, then waits. The four timers run at
the same time, so the run takes about one second.

`time` here is Time::HiRes's, which measures in fractions of a second.
`%.0f` rounds to whole seconds, as the exact time varies a little from
run to run.

**What can go wrong**

Nothing here, but the saving depends on the work. Waiting on a timer, a
web server or a database server costs your program nothing, so many
waits can overlap. Work that keeps the CPU busy, such as resizing an
image, can't overlap like that in one process. For that work, use
Ekorn::Pipeline::Workers instead.

**Where next**

[Choose how many run at once](#choose-how-many-run-at-once) shows
what the first argument does when there are more values than that.

### Choose how many run at once

**The problem**

You have more values than you want to look up at the same time. A web
server may refuse you if you send it a hundred requests at once, for
one. You'd like to set a limit.

**You'll need**

Ekorn::Pipeline::Futures, Future::AsyncAwait and IO::Async:

```sh
cpanm Ekorn::Pipeline::Futures Future::AsyncAwait IO::Async
```

**The program**

```perl
use v5.36;
use Future::AsyncAwait;
use IO::Async::Loop;
use Ekorn::Pipeline;
use Ekorn::Pipeline::Futures qw(in_futures);

my $loop = IO::Async::Loop->new;

# Count how many look-ups are waiting at once, and the most there were.
my $waiting = 0;
my $most    = 0;

async sub look_up ($name) {
    $waiting++;
    $most = $waiting if $waiting > $most;
    await $loop->delay_future(after => 0.1);
    $waiting--;
    return "found $name";
}

my $pipeline = Ekorn::Pipeline->new(in_futures(2, \&look_up));
my @found    = $pipeline->(qw(Abba Blur Cream Dido Elbow Free));

say scalar(@found), " found, at most $most at once";    # 6 found, at most 2 at once
```

**How it works**

The first argument to `in_futures`, 2 here, is the most it will have
on the go at once. When two are waiting, the stage stops taking new
values and waits for one to finish. Then it takes the next.

So six look-ups run two at a time, and every one still gets done.

The count includes results that are ready but waiting for their turn
to go on, as the next recipe explains. So it's a limit on what the
stage holds, as well as on what it's waiting for.

**What can go wrong**

The number must be a whole number, 1 or more. Anything else croaks as
the stage is made:

```perl
use v5.36;
use Ekorn::Pipeline::Futures qw(in_futures);

eval { in_futures(0, sub ($name) {"found $name"}) };
print $@;    # Expected a number in flight of 1 or more at ...
```

The limit is on the stage as a whole. It isn't a limit on how fast
requests are sent, and it isn't a limit for each web server. For those,
see your HTTP client's own settings, which chapter 2 covers.

**Where next**

[Get the results in the order the values came](#get-the-results-in-the-order-the-values-came)
shows what happens when some look-ups finish before others.

### Get the results in the order the values came

**The problem**

Some look-ups are quicker than others. You want the results in the
same order as the values you gave, so that each result lines up with
its value.

**You'll need**

Ekorn::Pipeline::Futures, Future::AsyncAwait and IO::Async:

```sh
cpanm Ekorn::Pipeline::Futures Future::AsyncAwait IO::Async
```

**The program**

```perl
use v5.36;
use Future::AsyncAwait;
use IO::Async::Loop;
use Ekorn::Pipeline;
use Ekorn::Pipeline::Futures qw(in_futures);

my $loop = IO::Async::Loop->new;

# Abba is the slowest, Blur the quickest.
my %seconds = (Abba => 0.3, Blur => 0.1, Cream => 0.2);

async sub look_up ($name) {
    await $loop->delay_future(after => $seconds{$name});
    say "$name is ready";
    return "found $name";
}

my $pipeline = Ekorn::Pipeline->new(in_futures(3, \&look_up));
my @found    = $pipeline->(qw(Abba Blur Cream));

say for @found;
# Blur is ready
# Cream is ready
# Abba is ready
# found Abba
# found Blur
# found Cream
```

**How it works**

The first three lines are printed by `look_up`, as each one finishes:
Blur first, Abba last.

The last three are the results. They're in the order the names went
in, not the order they finished. `in_futures` holds Blur's and Cream's
results until Abba's is ready, then passes all three on in turn.

This is what `in_futures` always does, so you can rely on it.

**What can go wrong**

Holding results back has a cost. While Abba is still waiting, the
results behind it can't go on, and they count towards the limit. With a
limit of 2 and one very slow value, the stage can sit idle, waiting
for it.

If the order doesn't matter to you, the next recipe avoids that.

**Where next**

[Get each result as soon as it's ready](#get-each-result-as-soon-as-its-ready).

### Get each result as soon as it's ready

**The problem**

You don't mind what order the results come in. You'd rather each one
went on as soon as it's ready, so one slow value holds up nothing else.

**You'll need**

Ekorn::Pipeline::Futures, Future::AsyncAwait and IO::Async:

```sh
cpanm Ekorn::Pipeline::Futures Future::AsyncAwait IO::Async
```

**The program**

```perl
use v5.36;
use Future::AsyncAwait;
use IO::Async::Loop;
use Ekorn::Pipeline;
use Ekorn::Pipeline::Futures qw(in_futures_any);

my $loop = IO::Async::Loop->new;

my %seconds = (Abba => 0.3, Blur => 0.1, Cream => 0.2);

async sub look_up ($name) {
    await $loop->delay_future(after => $seconds{$name});
    return "found $name";
}

my $pipeline = Ekorn::Pipeline->new(in_futures_any(3, \&look_up));

say for $pipeline->(qw(Abba Blur Cream));
# found Blur
# found Cream
# found Abba
```

**How it works**

`in_futures_any` is the same as `in_futures` in every way but one: it
passes each result on as soon as it's ready. Blur finishes first, so
its result comes first.

The `use` line names it, `qw(in_futures_any)`, as this program uses
no other.

**What can go wrong**

Every value still gets its result. `in_futures_any` doesn't stop at the
first result, as Future's `needs_any` does. To keep only the first,
put a stage after it that stops the run, which a later chapter shows.

Once results can come in any order, you can't tell which value a
result belongs to by its place. Put what you need in the result itself,
as `"found $name"` does here.

**Where next**

[Name the value, rather than reading `$_` after waiting](#name-the-value-rather-than-reading-_-after-waiting).

### Name the value, rather than reading `$_` after waiting

**The problem**

Ekorn stages let you write `$_` for the value, as `map` and `grep` do.
`in_futures` does too. But a block that waits needs care with it.

**You'll need**

Ekorn::Pipeline::Futures, Future::AsyncAwait and IO::Async:

```sh
cpanm Ekorn::Pipeline::Futures Future::AsyncAwait IO::Async
```

**The program**

```perl
use v5.36;
use Future::AsyncAwait;
use IO::Async::Loop;
use Ekorn::Pipeline;
use Ekorn::Pipeline::Futures qw(in_futures);

my $loop = IO::Async::Loop->new;

my $pipeline = Ekorn::Pipeline->new(
    in_futures(3, async sub {
        my $name = $_;    # read $_ before the first await
        await $loop->delay_future(after => 0.1);
        return "found $name";
    }),
);

say for $pipeline->(qw(Abba Blur Cream));
# found Abba
# found Blur
# found Cream
```

**How it works**

The stage calls the block with the value in `$_`, and as its argument.
Until the block's first `await`, `$_` is its value, as you'd expect.

At an `await`, the block stops, and Perl goes back to the stage. When
the block carries on, `$_` is whatever the stage was doing then, which
is usually another value.

So the block copies `$_` into `$name` first, and uses `$name` after.
Naming the value in the sub's signature, as in `async sub ($name)`,
does the same, and is the safest habit.

**What can go wrong**

Read `$_` after the `await`, and you get the wrong value, with no
warning:

```perl
use v5.36;
use Future::AsyncAwait;
use IO::Async::Loop;
use Ekorn::Pipeline;
use Ekorn::Pipeline::Futures qw(in_futures);

my $loop = IO::Async::Loop->new;

my $pipeline = Ekorn::Pipeline->new(
    in_futures(3, async sub {
        await $loop->delay_future(after => 0.1);
        return "found $_";    # a mistake: $_ is read after waiting
    }),
);

say for $pipeline->(qw(Abba Blur Cream));
# found Cream
# found Cream
# found Cream
```

Each block carries on while the stage is handling Cream, the last
value, so every result says Cream. With other values or stages, it
could be any of them.

The same goes for anything else that changes as the run goes on, such
as Ekorn's `result_original` and `result_number`: read them before the
first `await`.

**Where next**

[Skip the wait when you already know the answer](#skip-the-wait-when-you-already-know-the-answer).

### Skip the wait when you already know the answer

**The problem**

Some answers you already have, perhaps from an earlier run. Only the
others need looking up.

**You'll need**

Ekorn::Pipeline::Futures, Future::AsyncAwait and IO::Async:

```sh
cpanm Ekorn::Pipeline::Futures Future::AsyncAwait IO::Async
```

**The program**

```perl
use v5.36;
use Future::AsyncAwait;
use IO::Async::Loop;
use Ekorn::Pipeline;
use Ekorn::Pipeline::Futures qw(in_futures);

my $loop = IO::Async::Loop->new;

my %known = (Blur => 'found Blur, without waiting');

async sub look_up ($name) {
    return $known{$name} if exists $known{$name};
    await $loop->delay_future(after => 0.1);
    return "found $name";
}

my $pipeline = Ekorn::Pipeline->new(in_futures(3, \&look_up));

say for $pipeline->(qw(Abba Blur Cream));
# found Abba
# found Blur, without waiting
# found Cream
```

**How it works**

An `async sub` doesn't have to wait. When it returns before reaching
an `await`, its answer is ready at once, and the stage passes it on in
its turn.

The block doesn't even have to be an `async sub`. If it returns
anything other than something to wait on, such as a plain string, the
stage takes that as its result:

```perl
use v5.36;
use Ekorn::Pipeline;
use Ekorn::Pipeline::Futures qw(in_futures);

my $pipeline = Ekorn::Pipeline->new(in_futures(3, sub ($name) {"found $name"}));

say for $pipeline->(qw(Abba Blur));
# found Abba
# found Blur
```

**What can go wrong**

Results still come in order. Blur's answer is ready at once, but with
`in_futures` it waits for Abba's before it goes on. Use
`in_futures_any` if it shouldn't.

**Where next**

[Use Mojolicious instead of IO::Async](#use-mojolicious-instead-of-ioasync).

### Use Mojolicious instead of IO::Async

**The problem**

Your program uses Mojolicious, or you'd rather it did. You'd like the
same stages, with Mojo's own event loop and its own `async` and
`await`.

**You'll need**

Ekorn::Pipeline::Futures, Mojolicious and Future::AsyncAwait. Mojo's
`async` and `await` are built on Future::AsyncAwait, version 0.52 or
later, but installing Mojolicious doesn't install it, so ask for it:

```sh
cpanm Ekorn::Pipeline::Futures Mojolicious Future::AsyncAwait
```

**The program**

```perl
use v5.36;
use Mojo::Base -strict, -async_await;
use Mojo::Promise;
use Ekorn::Pipeline;
use Ekorn::Pipeline::Futures qw(in_futures);

# A look-up that takes one second, on Mojo's loop.
async sub look_up ($name) {
    await Mojo::Promise->timer(1);
    return "found $name";
}

my $pipeline = Ekorn::Pipeline->new(in_futures(3, \&look_up));

say for $pipeline->(qw(Abba Blur Cream));
# found Abba
# found Blur
# found Cream
```

**How it works**

It's the first recipe again, with two lines changed.

`use Mojo::Base -strict, -async_await` gives you Mojo's `async` and
`await` in place of Future::AsyncAwait's. Its `async sub` returns a
Mojo::Promise, which is Mojo's kind of Future.

`Mojo::Promise->timer(1)` is a promise that's kept after one second,
on Mojo's loop. There's no loop to make: Mojo has one already.

The stage doesn't need to be told which loop you use. It waits on
whatever it's given, in the way `await` would.

**What can go wrong**

Without Future::AsyncAwait 0.52 or later, the `use Mojo::Base` line
croaks, before anything runs: "Future::AsyncAwait 0.52+ is required for
async/await". Install it, as above.

Once `-async_await` is on a package's `use Mojo::Base` line, every
`async sub` in that package returns a Mojo::Promise, even with
`use Future::AsyncAwait` there too. That's no problem for these
stages, which wait on either.

Don't run these stages inside a Mojolicious web app's request handler,
where Mojo's loop is already running. That has a chapter of its own.

**Where next**

Chapter 2 makes real web requests, with both IO::Async and Mojolicious.
