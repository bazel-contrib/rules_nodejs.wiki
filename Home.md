# Migrating to rules_nodejs 0.30

In prior releases, Bazel installed a copy of the `node_modules` tree in its private external directory. This meant that you typically had to install dependencies twice, and if you wanted to do some println debugging in the `node_modules` directory, you had to know where this other copy is installed.

As of Bazel 0.26, there is a new feature called "managed directories" which allows Bazel to reference the same `node_modules` directory that your package manager creates and that the editor uses to resolve tools like TypeScript. This feature is now enabled by default.

> You must update your Bazel dependency to 0.26 or greater before updating rules_nodejs to 0.30.
>
> Bazel 0.26 is currently in RC and schedule to be release in May. The latest version at the time of writing is 0.26.0-rc13. You can get this version by adding `"@bazel/bazel": "0.26.0-rc13"` to your package.json and use `./node_modules/.bin/bazel` or `yarn bazel`.
> 
> If you want to upgrade to rules_nodejs 0.30 without using managed_directories and updating to Bazel 0.26.0 you can still do this but you must add a `symlink_node_modules = False` attribute to all of your `yarn_install` and `npm_install` rules.

To use managed directories, make these changes to your app:

* update `WORKSPACE` to rules_nodejs 0.30.0 release
* add `build --experimental_allow_incremental_repository_updates` to `.bazelrc`
* make sure you don’t have multiple `yarn_install`/`npm_install` rules referencing the same package.json
* add to `WORKSPACE` the `managed_directories` of all your `yarn_install`/`npm_install` rules. This typically looks like:
    ```python
    workspace(
      name = "my_wksp",
      managed_directories = {"@npm": ["node_modules"]}
    )
    ```
* add the same `node_modules` directories as lines in `.bazelignore` - these contain BUILD files that only work when Bazel references them externally

## Opting out

If the managed_directories feature breaks you, please file an issue on this repo to let us know. Then you can proceed to 0.30 release without the feature by adding `symlink_node_modules = False` to any affected `npm_install`/`yarn_install` rules.

# Migrating to rules_nodejs 0.13

We are making a breaking change for version 0.13, related to loading npm dependencies.

`nodejs_binary` and other rules that depend on it typically accept a `node_modules` attribute. This attribute was optional and defaulted to `@//:node_modules`, which means "find the `node_modules` target in the root of the workspace where the build is happening."

However, we now are moving to a model where npm dependencies can be expressed as `deps` (or `data`) of rules. That means that a `nodejs_binary` that requests specific npm modules as dependencies wants to get no additional modules through the `node_modules` attribute.

To make this possible, `node_modules` will now default to an empty filegroup. To unbreak your code, you can typically just set `node_modules = "@//:node_modules"` - that is, inline the previous default into an explicit attribute.

As of 0.13.2, this also applies to `rollup_bundle` which has a `node_modules` attribute that now defaults to an empty filegroup.

### Bazel version 0.17.1

Bazel version 0.17.1 is required as of version 0.13.0 in order to support fined grained npm dependency labels. Bazel 0.17.1 adds support for `@` in label names which is required for labels such as `@npm//:@types/jasmine`.

### jasmine_node_test now executes only *spec.js and *test.js files

We used to take all transitive JS files and hand them to Jasmine as specs.
This causes a problem when some files have global side-effects (e.g. calling `process.exit`)
We now filter only files ending with `spec.js` or `test.js` and ask Jasmine to execute those.