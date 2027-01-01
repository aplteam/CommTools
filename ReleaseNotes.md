# Release notes

## Version 3.3.0

### Strict mode

`SetStrictMode` added: after `CommTools.SetStrictMode 1` the functions never wait for input. When no automation matches they signal event 812 instead, and the message names the function and the question. An unattended test can therefore no longer hang without telling why. Strict mode is off by default.

### Changes you might notice

* When automation provides a value that is not accepted, `AskForNumber` and `AskForText` now signal event 11. So far they were caught in an endless loop or asked the user.
* `YesOrNo` signals event 11 when automation provides an empty answer and there is no default. So far it returned an empty vector.
* `YesOrNo` now always returns a scalar. So far it returned a one-element vector when the user answered the question.
* With automation in place, only a first word that ends with an `@` is an alias. So far `YesOrNo`, `Select` and `Pause` took any text in front of an `@` for one, so "Send mail to joe@x.com?" was shown as "x.com?". If you use an alias with a space in it, rename it.
* `AskForNumber` accepts negative numbers with an ordinary minus sign (`-5`) from the user.

### Bug fixes

* `AskForText` cut off everything up to the last colon entered by the user: `https://x.org/a` came back as `/x.org/a`
* Workaround for a problem in Ride: the last choice and the last line of the help of `Select` could come up blank
* Workaround for another problem in Ride: the line printed by `Select` and `Pause` could be broken before it reached `⎕PW`
* `Select` ignored all flags when the caption had just one character

There are many more bug fixes, see the version history for the full list.

## Version 3.2.0

`CommTools` now has a public interface: only the functions meant to be used are available, everything else is internal. That was always intended, but had been missing from the start.

## Version 3.1.0

* `SetOnWait` and `UnsetOnWait` added: `SetOnWait` establishes a function that is called whenever a `CommTools` function is about to wait for input from the user, typically for notifying the user
* `Select` improvements
  * Accepts a fourth positional parameter `quitFlag`: it decides whether the user may enter "q" (for quit), independently of `mustFlag`. A selection can therefore be enforced while the user may still quit. `quitFlag` defaults to `~mustFlag`, which is the behaviour so far.
  * Uunderstands ranges now: `2-4` is "1 2 3 4" and `a~2-4` is "all but 2, 3 and 4"
  * Offers "(Get help with ?)" now because adding all options by default got too noisy.
* Bug fixes
  * `FindAutomationIndex`, and therefore `AddAutomation`, threw a RANK ERROR when `∆Automation` held 
    a one-character ID, such as th  `*` of `Pause`, and the ID in question was an alias
  * `Pause` threw a RANK ERROR when `∆Automation` held a `*` row as well as an alias row
  * `Pause` ignored a `*` row as soon as there were other `Pause` rows: a message that matched none
    of them stopped and waited for the user
  * `YesOrNo` threw a RANK ERROR when `∆Automation` held a one-character ID and the question had an alias

## Version 3.0.1

Bug fix: the new Select-syntax (entering "q" results in ¯1) could not be automated.

## Verssion 3.0.0

Breaking change: `Select` now returns ¯1 if the user enters "q" for quit. ⍬ is now only returned when the user did not enter anything (=did not make a selection).

## Version 2.0.0

With version 2.0.0 two breaking changes were introduced:

### Identifying a message/question/caption has changed

In the past, when message/question/caption was specified for automation and could not be identified, the `CommTools` functions tried to identify it by comparing it with the beginning of the actually used message/question/caption. In other words: using `⍷` rather than `≡`.

This feature has been removed: it potentially identified different calls with the same shortened message/question/caption.

Instead your are advised to use aliases: they don't allow ambiguity and they are easy to use.

### Names of the automation variables

Prior to version 2.0.0, every function had it's own variable for automation. That made things more complex than necessary.

Now there is just one global variable doing the automation: `∆Automation`. It's stil optional, so it only exist in case automation is attempted. It has four columns:

1. Type, which must be one of the major functions offered by `CommTools`: `AskForNumber`, `AskForText`, `Pause`, `Select` or `YesOrNo`
2. The identifier: either exactly the message/question/caption used, or an alias
3. The result to be returned in case of a match
4. Counter (how many times was this line triggered)

Note that there are now two Helpers available for creating/modifying this variable: `AddAutomation` and `ListAutomation`.




