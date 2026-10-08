# nlsearch: building, releasing and publishing it, for free

This is the hands-on guide for the [nlsearch](https://github.com/SMSian/nlsearch)
repo: how the GitHub Actions build works, how a release gets onto the Releases
page, how to publish the docs on the wiki and as a website, and what "making it
live" means for this project. Everything here runs on GitHub's free tier.

The same text is on the repo's wiki (Home page) and on the documentation site,
so people can read it without cloning anything.

---

## 1. What a release is

A plugin only loads into the exact Elasticsearch version it was compiled
against. So every release is named

    <plugin version>-<elasticsearch version>      e.g.  0.1-alpha-9.5.5

and the tag that produces it is the same with a `v` in front:

    v0.1-alpha-9.5.5

The zip that ends up on the Releases page is `nlsearch-0.1-alpha-9.5.5.zip`.
When Elasticsearch 9.5.6 comes out you do not change any code, you push a tag
`v0.1-alpha-9.5.6` and a new release appears, built against 9.5.6.

## 2. The GitHub Actions build (CI)

Two workflow files live in `.github/workflows/`:

| file          | runs when                       | does |
|---------------|---------------------------------|------|
| `build.yml`   | every push to `main`, every PR  | `./gradlew test bundle`, keeps the zip as a build artifact for 90 days |
| `release.yml` | a tag starting with `v` is pushed | builds for the Elasticsearch version in the tag, runs the tests, creates the GitHub release and attaches the zip |

Both use the free `ubuntu-latest` runner, JDK 21 from `actions/setup-java`, and
`gradle/actions/setup-gradle` so the dependency cache is reused between runs.

Cost: GitHub Actions is free without limits for public repositories. For a
private repository the free plan includes 2,000 minutes a month; one build of
this plugin takes about 3 minutes.

Nothing has to be configured for this. The workflows use the `GITHUB_TOKEN`
that GitHub creates for every run; the release workflow asks for
`permissions: contents: write` so that token may create releases. There is no
secret to add.

### Turning it on the first time

1. Push the repo to GitHub (already done, `main` branch).
2. Open the repo on github.com, go to the **Actions** tab. If GitHub asks
   "Workflows aren't being run on this repository", click **I understand my
   workflows, go ahead and enable them**. Public repos usually have this on
   already.
3. Settings -> Actions -> General -> Workflow permissions: **Read and write
   permissions** must be selected (it is the default for new repos). The
   release job needs it to create releases.

### Watching a build

Actions tab -> pick the run -> the `build` job shows every step. The zip is at
the bottom of the run page under "Artifacts".

## 3. Making a release

From your machine, on the `main` branch, with everything committed:

```bash
git tag v0.1-alpha-9.5.5
git push origin v0.1-alpha-9.5.5
```

That is all. Within a few minutes the Releases page
(https://github.com/SMSian/nlsearch/releases) shows "nlsearch 0.1-alpha for
Elasticsearch 9.5.5" with `nlsearch-0.1-alpha-9.5.5.zip` attached and release
notes generated from the commits. Tags containing `alpha`, `beta` or `rc` are
marked as pre-releases automatically.

Anyone can then install the plugin straight from that URL:

```bash
bin/elasticsearch-plugin install https://github.com/SMSian/nlsearch/releases/download/v0.1-alpha-9.5.5/nlsearch-0.1-alpha-9.5.5.zip
```

### Releasing for another Elasticsearch version

```bash
git tag v0.1-alpha-9.5.6
git push origin v0.1-alpha-9.5.6
```

The workflow takes the last part of the tag as the Elasticsearch version and
passes it to Gradle (`-PesVersion=9.5.6`). If that version does not compile
against the plugin, the release fails and the Actions log tells you why.

### Bumping the plugin version

The default plugin version is in `build.gradle` (`version = ... '0.1-alpha'`).
The release workflow overrides it from the tag (`-PpluginVersion=0.1-alpha`),
so a tag `v0.2-9.5.5` releases as 0.2 without editing anything. Update the
default in `build.gradle` too when you move on, so local builds match.

### If you would rather do it by hand

Build locally (`./gradlew bundle`), then on GitHub: Releases -> **Draft a new
release** -> choose or create the tag `v0.1-alpha-9.5.5` -> title
"nlsearch 0.1-alpha for Elasticsearch 9.5.5" -> drag
`build/distributions/nlsearch-0.1-alpha-9.5.5.zip` into the assets box -> tick
"pre-release" -> Publish. A ready-built copy of that zip is next to this file in
your Downloads folder.

### Deleting a bad release

Releases page -> the release -> Delete. Then delete the tag:
`git push origin :refs/tags/v0.1-alpha-9.5.5` and `git tag -d v0.1-alpha-9.5.5`.
Push the tag again after fixing things.

## 4. The wiki

The wiki is a separate git repository next to the main one. GitHub only creates
it when the first page is made through the website, so:

1. Open https://github.com/SMSian/nlsearch/wiki and click **Create the first
   page**. Call it `Home`, paste this document, save. (Ready-made pages are in
   `~/Downloads/nlsearch-wiki/`: `Home.md`, `Installing.md`,
   `Chat-bots-and-sessions.md`, `Troubleshooting.md`. Once the first page
   exists you can push that whole folder with git, see step 2.)
2. From then on it can be edited either on the website or with git:

   ```bash
   git clone git@github.com:SMSian/nlsearch.wiki.git
   cd nlsearch.wiki
   # edit Home.md, add pages like Installing.md, Chat-bots.md ...
   git add . && git commit -m "update" && git push
   ```

   Every `.md` file becomes a page; the file name is the page title.

Settings -> General -> Features -> **Wikis** has to be ticked (it is by
default) and, if you want only you to edit it, tick "Restrict editing to
collaborators only". Reading is public for a public repo.

Suggested pages: `Home` (this guide), `Installing`, `Settings and providers`,
`Chat bots and sessions`, `Troubleshooting`.

## 5. The documentation site (GitHub Pages)

The `docs/` folder in the repository is published as a website at
<https://smsian.github.io/nlsearch/>. It is plain Markdown rendered by Jekyll
with one of GitHub's built-in themes, set in `docs/_config.yml`.

To turn it on, once:

1. Repository **Settings** -> **Pages**.
2. Source: **Deploy from a branch**.
3. Branch: **main**, folder: **/docs**. Save.

GitHub builds the site and the URL appears on that page a minute later. After
that every push to `main` that touches `docs/` rebuilds it; the progress shows
up under the Actions tab as a "pages build and deployment" run.

The pages are:

| file | page |
|------|------|
| `docs/index.md` | the landing page |
| `docs/installing.md` | Elasticsearch, the plugin, a model |
| `docs/chat-bots.md` | the request loop and the response |
| `docs/releasing.md` | this document |
| `docs/troubleshooting.md` | what the errors mean |

Each file starts with a small front matter block (`---` / `title:` / `---`).
Without it Jekyll copies the file through raw and the theme is not applied.

To change the look, swap `theme:` in `docs/_config.yml` for another
[supported theme](https://pages.github.com/themes/), for example
`jekyll-theme-minimal` or `jekyll-theme-slate`.

## 6. The jar on GitHub Packages

Every tag also publishes the jar to GitHub Packages, the Maven repository
attached to this repository. The release workflow does it with the token GitHub
gives the run, so again there is no secret to add; the job just asks for the
`packages: write` permission.

What goes up, under `org.aeruto:nlsearch:<plugin>-<elasticsearch>`:

| file | what it is |
|---|---|
| `nlsearch-0.1-alpha-9.5.5.jar` | the plugin classes on their own |
| `nlsearch-0.1-alpha-9.5.5-sources.jar` | the source, so an IDE can step into it |
| `nlsearch-0.1-alpha-9.5.5-plugin.zip` | the installable bundle, the same one as on the Releases page |
| `nlsearch-0.1-alpha-9.5.5.pom` | the dependencies |

**To install the plugin you still want the zip**, either from the Releases page
or the `-plugin.zip` above. The bare jar is not installable on its own: it holds
no dependencies, no `plugin-descriptor.properties` and no entitlement policy.
The jar is there for reading the code and for building something on top of it.

Using it from another project, with Gradle:

```groovy
repositories {
    maven {
        url = uri('https://maven.pkg.github.com/SMSian/nlsearch')
        credentials {
            username = findProperty('gpr.user')
            password = findProperty('gpr.key')
        }
    }
}

dependencies {
    compileOnly 'org.aeruto:nlsearch:0.1-alpha-9.5.5'
}
```

or Maven:

```xml
<repository>
  <id>github</id>
  <url>https://maven.pkg.github.com/SMSian/nlsearch</url>
</repository>

<dependency>
  <groupId>org.aeruto</groupId>
  <artifactId>nlsearch</artifactId>
  <version>0.1-alpha-9.5.5</version>
</dependency>
```

One wrinkle worth knowing: GitHub requires a token to **read** Maven packages,
even public ones. Anyone consuming it needs a personal access token with
`read:packages`, put in `~/.gradle/gradle.properties` as `gpr.user` and
`gpr.key`, or in `~/.m2/settings.xml`. That is a GitHub rule, not something this
project chose. The zip on the Releases page needs no token at all, which is why
the install instructions point there.

Publishing by hand needs a classic token with `write:packages`:

```bash
GITHUB_ACTOR=<you> GITHUB_TOKEN=<token> ./gradlew publish
```

Packages show up under the repository's **Packages** section on the right of
the code page, and at
<https://github.com/SMSian/nlsearch/packages>. Deleting a published version is
done from there; a version cannot be overwritten, so a re-released tag needs
the old version deleted first if the contents changed.

## 7. Maven Central

Publishing to Maven Central happens in CI, on the same tag push as everything
else. There is nothing to run on your own machine.

The step is last in the release workflow and marked `continue-on-error`, so if
Central is rate limiting, the namespace is not verified yet or the signing key
is missing, the GitHub release and the GitHub Package above it are already done
and unaffected. With nothing configured it prints what is missing and exits
cleanly, leaving the rest of the release green.

### Turning it on

Four repository secrets, set once, under **Settings** -> **Secrets and
variables** -> **Actions**:

| secret | what goes in it |
|---|---|
| `CENTRAL_USERNAME` | the `<username>` from the Sonatype token |
| `CENTRAL_PASSWORD` | the `<password>` from the Sonatype token |
| `SIGNING_KEY` | the armoured GPG private key, `-----BEGIN` line included |
| `SIGNING_PASSWORD` | that key's passphrase |

And one variable, on the **Variables** tab beside them:

| variable | what goes in it |
|---|---|
| `MAVEN_GROUP` | the namespace you verified, for example `io.github.smsian` |

Central only accepts a groupId you have proved you own, which is why the
namespace is a variable rather than fixed in `build.gradle`. Leave it unset and
the build falls back to `org.aeruto`, which Central will reject unless you own
`aeruto.org`.

After that, every `git push origin v<version>` publishes there along with
everything else. The upload lands in staging and the workflow sends the extra
request the Portal needs to be told it is finished; release it from
<https://central.sonatype.com/publishing/deployments>.

The reason to bother, given the jar is already on GitHub Packages: Central
needs no token to read, so anyone can depend on it with one line.

```groovy
implementation 'io.github.smsian:nlsearch:0.1-alpha-9.5.5'
```

## 8. Making it live, start to finish

In order:

1. **Code on GitHub**: `main` holds the plugin source, build files, README,
   Bruno collection and the two workflows. Nothing else; local Elasticsearch,
   Ollama, build output and IDE files are ignored by `.gitignore`.
2. **CI green**: the `build` workflow passes on `main` (Actions tab).
3. **Release**: push the tag `v0.1-alpha-9.5.5`; check the Releases page shows
   the zip.
4. **README points at it**: the install command in the README uses the release
   URL, so it works the moment the release exists.
5. **Wiki**: create the Home page with this guide; add more pages as needed.
6. **Pages**: Settings -> Pages -> main / docs, so the site goes live.
7. **Packages**: check the jar appeared under the repository's Packages.
8. **Central** (optional): verify a namespace, add the four secrets, and the
   next tag publishes there too.
9. **Tell people**: the repo description and topics (Settings -> General ->
   Topics: `elasticsearch`, `elasticsearch-plugin`, `langchain4j`, `ollama`,
   `natural-language`, `chatbot`) make it findable on GitHub search.

For someone to use it they need: Elasticsearch 9.5.5, the zip from the
release, and a model (Ollama with `qwen2.5-coder:7b` works out of the box, or
an API key for OpenAI, Anthropic or Gemini in `elasticsearch.yml`). The README
has the three commands.

## 9. Local build, for reference

```bash
git clone git@github.com:SMSian/nlsearch.git
cd nlsearch
./gradlew test            # unit tests
./gradlew bundle          # build/distributions/nlsearch-0.1-alpha-9.5.5.zip
./gradlew bundle -PesVersion=9.5.4   # for another Elasticsearch version
```

Needs JDK 21 or newer on the machine that builds; the plugin itself runs on the
JDK bundled with Elasticsearch.

