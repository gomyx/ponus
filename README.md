# ponus

Cookie attribute checker tool: ponus reads saved response headers and grades every `Set-Cookie` line, using nothing outside the Go standard library.

ponus, a session cookie grader written in Go

## Reading material

- USAGE.md lists each switch and return value
- DESIGN.md records why grades use letters
- FAQ.md covers disputes about individual grades
- CHANGELOG.md notes behaviour that moved between releases
- EXAMPLES.md holds header dumps beside their graded output
- prebuilt binaries are attached to each release, and longer notes sit in the project wiki

## The reason it exists

A login cookie can look fine in the browser and still be exposed. The `__Host-` prefix only works if the cookie is `Secure`, has `Path=/` and names no `Domain`; break one condition and the browser silently throws the whole cookie away. Separately, leaving out `SameSite` hands the decision to each browser's default.

## Running it

```sh
ponus grade headers.txt
```

From a Go program:

```go
report, err := ponus.Grade(os.Stdin, ponus.Options{MinGrade: "B"})
if err != nil {
	log.Fatal(err)
}
```

The process returns 0 when all cookies reach the required grade, 3 when at least one falls short, and 7 when the dump holds no parsable header.

## Traps it looks for

- `SameSite=None` without `Secure` is rejected outright by current browsers.
- A cookie larger than 4096 bytes, name and value included, may be dropped without any message.
- Setting `Domain=corp.internal` shares a session with every subdomain, including abandoned ones.
- When both `Max-Age` and `Expires` appear, the former takes precedence.

## Installing

```sh
go install ./cmd/ponus
```

Go 1.22 is the floor. The binary is static and about 3 MB.

## Switches

| Switch | Result |
|---|---|
| `--floor B` | lowest acceptable letter |
| `--session sid,auth` | names to judge by the strict session rules |
| `--table` | align columns for reading in a terminal |
| `--har capture.har` | pull headers from a browser capture |

## Where it stops

It cannot tell whether a value is guessable or whether the server ever expires it.

## Sending fixes

A header line that received the wrong grade, pasted verbatim with the secret replaced by zeros, is the fastest route to a patch.

## Notes on browser behaviour

`HttpOnly` hides a value from page scripts but not from the network. `Secure` keeps it off unencrypted connections. `Partitioned` gives an embedded third party a separate jar for each top level site. Browsers cap the number of cookies per domain at a few hundred and evict the oldest first. A deletion only works when name, path and domain all match those used at creation. Names beginning `__Secure-` demand the `Secure` attribute and nothing more.

## A graded dump

```
A  __Host-sid     all protections present
C  theme          no SameSite, readable by scripts
F  auth           SameSite=None but not Secure
B  cart           Domain widens scope to 14 hosts
F  prefs          4210 bytes, over the size cap
```

## How it is checked

Forty header dumps live in the `golden` folder with their graded output. A build fails if a single character differs, and each repaired misgrade adds one more dump.

## Decisions

A grade is the lowest of the individual findings, never an average, because one missing flag is enough to lose a session. Names that look like sessions are only treated as such when you list them, so the grader does not guess. Graded lines are printed in the order received.

## Releases so far

- 0.3.2: reads capture files and understands `Partitioned`.
