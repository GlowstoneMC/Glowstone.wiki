# Glowstone Release Process

We release Glowstone versions on a monthly basis, as well as every time we update the protocol to a new version. This article details what are the criteria for making a new release, as well as the process to make these releases.


## Release schedule

Because we release Glowstone at the end of each month, our versioning scheme uses the `<YYYY>.<Month>` format. (where `Month` is the month that is just ending)

If Mojang releases a new version, in which the protocol is modified and incompatible with the previous version, a release should be published before that new version's implementation is pushed to the master branch. In that case, the versioning scheme becomes `<YYYY>.<Month>.<Increment>`, where `Increment` starts at `0`.

**For example**, we started the `2017.8` release with the 1.12 version. A few days later, Mojang released 1.12.1, which has an incompatible protocol with the 1.12. So, we released `2017.8.0` first, then started the `2017.8.1` release to then push the 1.12.1 implementation.

## Release process

Publishing a release is fairly straight-forward, but there are multiple steps in the process:

1. Write the draft for the release blog post on the Beta site (including change notes and other community happenings)
2. Finalize the release in Git
    * Edit the `pom.xml` file's `<version>` value to remove the `-SNAPSHOT` suffix.
    * Commit this change with the message `Finalize YYYY.Month[.Increment]`
    * Push the commit, wait for the CI build to complete and download the release artifact
3. Create a new Github release at the latest commit
    * The title and tag name for the release should be the release version (e.g. `2017.8.0`)
    * Upload the artifact you downloaded from the CI build and rename the artifact to `glowstone.jar`
    * Set the summary to `Monthly release of Glowstone for <Month>. [Changelog here](https://beta.glowstone.net/news/<news post ID>).`
    * Include a screenshot related to the release's content if you want!
    * Publish the Github release
4. Publish the release blog post on the site
    * Make sure you link the Github release in the blog post, and link the blog post in the Github release
    * This will announce the post on Twitter and Discord
        * Feel free to use `@everyone` on the `#updates` channel on Discord to notify people of the release.
5. Start the next release schedule
    * Edit the `pom.xml` file's `<version>` value to add the `-SNAPSHOT` suffix and increment the version/month.
    * Commit this change with the message `Start YYYY.Month[.Increment] snapshot`, and push!