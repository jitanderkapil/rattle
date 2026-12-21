# Hello World Test Notes

- Verified anthropics/rattle is official, created 17 Dec 2026, Apache-2.0.
- Hello program: rattle/tests/programs/hello/src/main.rt prints hello, expected output hello.
- Build requirement: x86-64 Linux AVX2, 32 GiB RAM, 4-6 hours bootstrap; test VM had 7 GiB, so build not run.
- Status: research preview, not maintained, not security audited, not for production.
- Next: run on 32 GiB Linux machine: ./bootstrap.sh then bazel run //tests/programs/hello
