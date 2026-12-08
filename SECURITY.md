# Security

matdol code viewer reads source files on your computer. Its analysis engine listens only on `127.0.0.1`
(this computer) and accepts only the viewer that started it (a random token per start). It makes no network
connection by itself; see [PRIVACY.md](PRIVACY.md).

If you find a security problem — for example a file that makes the program run something, or a way for another
program or user to reach the engine — please **do not open a public issue**. Use GitHub's
*Report a vulnerability* (Security tab → Advisories) for this repository, with the version, your OS and the steps
to reproduce. You will get an answer as soon as possible.
