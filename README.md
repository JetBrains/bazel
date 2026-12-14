# bazel-jetbrains-build

JetBrains build of [Bazel](https://github.com/bazelbuild/bazel): upstream Bazel (tag in `bazel-tag.txt`) plus the patches in `patches/`.

### Releasing a new Bazel version

1. Update `bazel-tag.txt` to the new tag and fix `patches/` if they no longer apply.
2. Push and wait for the **Build** workflow to pass.
3. Run the **Publish** workflow on the same commit.
