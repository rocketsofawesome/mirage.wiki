# Developing Locally

Usually, `npm link` is a solid choice for developing `node_modules` locally. But our dependencies would need some maintenance first.

For now, I developed `mirage` alongside `quark-ui` by doing the following:

`cd` into `mirage` within parent project — in this case, `quark-ui`:

```
cd node_modules/\@rocketsofawesome/mirage
```

Run `npm install`.

Apply your changes to files in `src` folder.

Run `npm run predeploy`.

At this point, parent project should be recompiling.

Confirm that new changes are present in `quark-ui`.

Apply those changes to local repository of `mirage`.

When the feature is ready, run `npm version patch` to add a commit that updates version in `package.json`.

Push changes to GitHub.

No need to build `mirage` after each change. Example PR: https://github.com/rocketsofawesome/mirage/pull/108.

Let me know if guide can be improved!