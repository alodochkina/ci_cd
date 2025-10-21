# ci_cd

A small CI/CD setup for the "Simple Bash Utils" project (implementations of cat and grep) using GitLab CI.

Repository layout
- cat/ — source, tests and Makefile for s21_cat
- grep/ — source, tests and Makefile for s21_grep
- build.sh, test.sh, style.sh, deploy.sh — helper scripts
- .gitlab-ci.yml — CI pipeline definition

Quick start (local)
1. Build
   - Run the build script:
     bash build.sh
   - Or use Make inside component folders:
     - cat: cd cat && make
     - grep: cd grep && make

2. Run tests
   - Run the test runner:
     bash test.sh
   - Individual test scripts:
     - [cat tests](cat/cat_test.sh)
     - [grep tests](grep/grep_test.sh)

3. Style checks
   - Run style script:
     bash style.sh
   - Each project uses clang-format via the Makefile style target:
     - [cat/Makefile](cat/Makefile)
     - [grep/Makefile](grep/Makefile)

4. Deploy (manual)
   - Copies built binaries to a remote host:
     bash deploy.sh

Key implementation points
- cat implementation and printing logic: [cat/s21_cat.c](cat/s21_cat.c) — see function [`s21_cat_print`](cat/s21_cat.c)
- grep implementation entry and argument handling:
  - [grep/s21_grep.c](grep/s21_grep.c) — [`main`](grep/s21_grep.c)
  - [grep/s21_grep_files.c](grep/s21_grep_files.c) — [`arguments`](grep/s21_grep_files.c)
  - [grep/s21_grep_flags.c](grep/s21_grep_flags.c) — [`s21_grep_flags`](grep/s21_grep_flags.c)

CI pipeline
- Defined in [.gitlab-ci.yml](.gitlab-ci.yml) with stages: build → style → test → deploy.
- build-job produces artifacts: src/cat/s21_cat and src/grep/s21_grep.

Contributing ideas
- Add more unit/integration tests and edge-case coverage.
- Add usage examples and expected outputs in README.
- Integrate pre-commit hooks for automatic formatting.

License
- The project is distributed under GPLv3 (see [LICENSE](LICENSE)).
