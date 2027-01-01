# CommTools

**Test interactive APL code without a human at the keyboard.**

User commands and utilities ask questions: yes or no, which item, what name. Code that waits for an answer normally cannot be tested unattended. With `CommTools` it can: a test supplies the answers in advance, and a counter proves that each question was really asked.

For the user, all prompts look and behave alike, and all of them can be interrupted.

## Automation in half a minute

Add an answer to the global `∆Automation` variable, and the function stops asking:

```apl
      CommTools.AddAutomation'YesOrNo' 'DeleteLogFile@' 'y'
      CommTools.ListAutomation''
 Type     ID              Returns  Counter
 ----     --              -------  -------
 YesOrNo  DeleteLogFile@  y              0
      CommTools.YesOrNo'DeleteLogFile@Delete /var/log/app-2026-08-31.log?'
1
```

The question was answered without a human, and the counter in `∆Automation` now says 1, so
a test can prove that the automation really did trigger.

`DeleteLogFile@` is an *alias*: a first word that ends with an `@` identifies the interaction, and the
alias is removed before the question is shown to a real user. That is what makes prompts
with a dynamic part, such as the filename above, automatable at all.

> [!TIP]
> Give a prompt an alias as soon as you write it. An interaction you cannot identify is an
> interaction you cannot automate, and interactions tend to grow a dynamic part later on.

When no entry matches, the function simply asks the user, so automation never gets in your
way. `CommTools.Cleanup` removes the variable again.

### Strict mode: fail, don't hang

In a test that runs unattended nobody answers a question that has no matching entry: the test hangs, and nothing tells you which question caused it. In strict mode the function signals event **812** instead of waiting, and the message names the function and the question:

```apl
      CommTools.SetStrictMode 1
      CommTools.YesOrNo'SendMail@Send the report now?'
YesOrNo: no automation for "SendMail@Send the report now?"
```

Strict mode is off by default. `CommTools.SetStrictMode 0` switches it off again; `Cleanup` does not, so the tests that follow stay protected.

## What it looks like

```apl
      list←'This.txt' 'That.txt' 'More.txt'
      'Select the file you want to process'CommTools.Select list
--- Select the file you want to process ------------------------------
  1. This.txt
  2. That.txt
  3. More.txt

Select one item (Get help with ?) :2
2
```

There are no dependencies, and nothing but `⎕` and `⍞` is involved, so this works in any session,
in Dyalog 18.0 or later, on all platforms.

## The functions

| Call                                        | Asks the user to         | Returns                                        |
|:--------------------------------------------|:-------------------------|:-----------------------------------------------|
| `YesOrNo 'Are you sure?'`                   | answer yes or no         | 1 or 0                                         |
| `'Which file?' Select list`                 | select from a list       | item number(s), `⍬` for none, `¯1` for "quit"  |
| `(CheckFn AskForText) 'Enter your name'`    | enter a character vector | the text entered, or a default                 |
| `(CheckFn AskForNumber) 'How many copies?'` | enter a number           | the number                                     |
| `Pause 'Make sure you are connected'`       | press `<enter>`          | shy 1, or 0 when automation skipped it         |

`AskForText` and `AskForNumber` are operators: the left operand is a check function that
gets what the user entered and returns 1 to accept it or 0 to ask again. Both return an
empty vector when the user just presses `<enter>`; pass a 1 as left argument to insist on
an answer, or give `AskForText` a character vector as left argument to define a default.

When `Select` allows several items, the user may enter ranges like `3-6` next to single
numbers, `a` for all items, or `a~` followed by numbers and ranges for all but those, as in
`a~10-40`. The prompt keeps none of that: it offers `(Get help with ?)`, and a `?` lists
what this particular call allows.

Invalid input is rejected and the interaction is repeated, so you never have to check the result for garbage. Leading spaces in your prompts are removed, and a question mark or a colon is added when you did not provide one.

## Why use it

* **It can be automated.** [See above](#automation-in-half-a-minute). This is what
  makes user commands testable.
* **It can be interrupted.** Due to a long-standing Dyalog bug you can issue neither a
  weak nor a strong interrupt while `⍞` waits for input. Entering `∘∘∘` gets you out.
* **One look and feel.** Every prompt your application shows is formatted the same way,
  no matter who wrote it.
* **You decide how much you insist.** Force a decision, or offer a default that
  `<enter>` accepts. `Select` takes just one item by default; ask for several, for all, or
  for a particular number of them, say exactly two, by passing `(2 2)`. You can also insist
  on a selection and still let the user quit.
* **It can tell you that it is waiting.** A long-running user command that finally asks a
  question does not have to sit there unnoticed. [See below](#knowing-when-the-session-waits).

## Knowing when the session waits

You start a user command that runs for a while, switch to something else, and meanwhile it
has stopped to ask you a question. To be told, hand the operator `SetOnWait` a function: 
`CommTools` calls it whenever it is about to wait for input.

For Windows, the package <https://github.com/aplteam/WindowsToast> can be used for this.

Example:

```
      ⎕WSID←'My APL Application'
      ]LoadPackages aplteam-CommTools,aplteam-WindowsToast 
      WindowsToast.Notify #.CommTools.SetOnWait 0
      CommTools.YesOrNo 'Are you sure?'
```

![Windows Toast](WindowsToast.png)

The function is called once per interaction, and never when it's automated, so test runs stay quiet.

`CommTools.UnsetOnWait` removes the function again; `Cleanup` leaves it alone.

## Usage

Load it into the workspace, into `#` or any namespace you like:

```
      ]Tatin.LoadPackages aplteam-CommTools 
```

User commands typically want it in `⎕SE`:

```
      ]Tatin.LoadPackages aplteam-CommTools ⎕SE
```

To make it part of a project, install it into the project's dependency folder instead:

```
      ]Tatin.InstallPackages aplteam-CommTools /path/to/your/project/packages
```

## Documentation

```
      ]ADoc CommTools
```

or call `CommTools.Help`, which does the same. It covers every function in detail, as well
as automation, aliases, the wildcard syntax and notifications.
[ReleaseNotes.md](ReleaseNotes.md) records the breaking changes between major versions.

## License

MIT, see [LICENSE](LICENSE).


