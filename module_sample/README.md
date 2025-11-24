# Module Sample

A basic Bazel module to build a c project, to prove a given RBE integration works.

Some note about the extra files in this folder:

* `Containerfile`: can be used to build a container image to run Bazel
* `run`: a shell script to run a container using the previously mentioned container image

NOTE: if you are using the provided container script, you should cd into `/workspace` after entering its shell.

To build the module targetting the remote CentOS Stream 10 runner/worker, run:

```
bazel build --config=cs10 //main:hello
```

To clean it up, run:

```
bazel clean --expunge
```
