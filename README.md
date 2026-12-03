# Retrofit Theme for Zed

A carefully crafted Zed theme with muted accent colors optimized for readability on dark backgrounds.

![Theme Preview](screenshots/retrofit-dark.png)

## Contributing

Issues and pull requests welcome!

## Release

1. Bump `version` in `extension.toml` and merge that change to `main`.
2. Tag the merge commit with the same version, without a `v` prefix, and push the tag:

   ```sh
   git switch main && git pull
   git tag 0.3.0
   git push origin 0.3.0
   ```

   Creating a GitHub release with a new tag does the same. Do one or the other, not both.

3. The `Release` workflow validates the theme, checks that the tag equals the version in `extension.toml`, and opens a pull request against [zed-industries/extensions](https://github.com/zed-industries/extensions) from the `snapsnapturtle/extensions` fork.
4. The new version is available in Zed after the Zed maintainers merge that pull request.

If the workflow fails:

- **Version check fails:** the tag and `extension.toml` differ. Delete the tag, fix the version on `main`, and tag again.
- **"Reference already exists":** a previous run left the branch `retrofit-theme-v<version>` in the fork. Delete that branch and re-run the job.
- **Authentication errors:** the `COMMITTER_TOKEN` secret is expired or lacks the `repo` and `workflow` scopes.
