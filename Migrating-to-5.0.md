# Adding rules_nodejs dependencies

Prior to 5.0, the build_bazel_rules_nodejs workspace had zero starlark dependencies, because transitive handling of them in `WORKSPACE` was so difficult for users to get right.
However now that Bazel has [bzlmod](https://docs.bazel.build/versions/main/bzlmod.html) to manage these transitive dependencies, we feel it's the right time to add dependencies.

You need to update your `WORKSPACE` file to include:

```
load("@build_bazel_rules_nodejs//nodejs:repositories.bzl", "nodejs_register_toolchains", "rules_nodejs_dependencies")

rules_nodejs_dependencies()

nodejs_register_toolchains(
    name = "nodejs",
    node_version = "12.14.1",
)
```

# Users of vendored yarn
# Users of "user managed dependencies"