# Migrating to rules_nodejs 0.13

We are making a breaking change for version 0.13, related to loading npm dependencies.

`nodejs_binary` and other rules that depend on it typically accept a `node_modules` attribute. This attribute was optional and defaulted to `@//:node_modules`, which means "find the `node_modules` target in the root of the workspace where the build is happening."

However, we now are moving to a model where npm dependencies can be expressed as `deps` (or `data`) of rules. That means that a `nodejs_binary` that requests specific npm modules as dependencies wants to get no additional modules through the `node_modules` attribute.

To make this possible, `node_modules` will now default to an empty filegroup. To unbreak your code, you can typically just set `node_modules = "@//:node_modules"` - that is, inline the previous default into an explicit attribute.

As of 0.13.2, this also applies to `rollup_bundle` which has a `node_modules` attribute that now defaults to an empty filegroup.

### Bazel version 0.17.1

Bazel version 0.17.1 is required as of version 0.13.0 in order to support fined grained npm dependency labels. Bazel 0.17.1 adds support for `@` in label names which is required for labels such as `@npm://@types/jasmine`.

### jasmine_node_test now executes only *spec.js and *test.js files

We used to take all transitive JS files and hand them to Jasmine as specs.
This causes a problem when some files have global side-effects (e.g. calling `process.exit`)
We now filter only files ending with `spec.js` or `test.js` and ask Jasmine to execute those.