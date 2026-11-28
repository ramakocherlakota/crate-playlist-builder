# Crate Playlist Builder

Browse your Apple Music library as a collapsible **Artist → Album → Song** tree, tick what you want, and build a playlist from it.

Live at **https://crate.ramakocherlakota.net**

## How it works

### The screen

The screen is a playlist list on the left and the open playlist on the right. Rename the playlist in place, search or filter the tree (**All songs / In playlist / Changes**), and tick songs. Search ignores capitals, accents and punctuation, so "ymca" finds "Y.M.C.A." and "beyonce" finds "Beyoncé". A ✕ in the box clears it, and the search isn't remembered between visits (the View settings and open folders are).

Along the top:

- the **library chip** (song count and date) opens a menu: load a newer library file, add a song that isn't in it (see below), see won't-sync warnings, or forget the library;
- **Undo** (or ⌘Z) reverses the last change;
- **Help** has the instructions.

Above the tree, **View** holds grouping (by album artist), album order (A–Z or by year), ignoring sort names, and expand/collapse all. Menus keep themselves on screen on narrow phones. **Review & apply** is enabled once something has changed.

On a phone, the playlist list and the playlist being edited are separate screens (with a back button). A bar at the bottom shows the change count and Review & apply; tapping the count opens a sheet listing the changes, each with Undo. To use Crate like an app, use Safari's Share → **Add to Home Screen**: the page supplies the icon and the name "Crate". It deliberately doesn't run as a full-screen web app, because that would have its own storage, separate from Safari's.

### The workflow

1. In Music on a Mac: **File → Library → Export Library…** and save the XML.
2. Load it on the page (or drag it on). Everything runs in your browser; nothing is uploaded. The library, your edits and your View settings are remembered in this browser (IndexedDB and localStorage) until you choose **Forget this library**.
3. Tick artists, albums or songs. Open any number of existing playlists (or start new ones) and switch between them; each keeps its own changes. Press ♪ next to a song to hear Apple's 30-second preview.
4. Open **Review & apply**. It lists exactly which songs each playlist will gain or lose, each with Undo. Under **Apply in Music**, get the generated AppleScript: **Copy script** or **Download script** on the Mac, or **Share script** (the main button on an iPhone/iPad) to AirDrop it to the Mac. Run it in Script Editor. One script covers every playlist you changed.
5. After the script has run, tell Crate, with **Mark as applied** under the script buttons. It becomes the highlighted button once you've copied, downloaded or shared the script.
   - With **Then save an updated Library.xml to iCloud Drive › Crate** ticked (the default), it offers **Load the updated Library.xml…** (opening the file picker) or **Just mark as applied**. Loading is more accurate: Crate sees exactly what the script did and says how many of your changes are now in Music, and anything the script couldn't do stays pending.
   - If a loaded `Library.xml` was saved before the script was made (iCloud Drive on another device can still hold the previous copy for a while), Crate says so and offers **Load it again…**, since that file can't show what the script did.
   - With the box unticked, Mark as applied asks you to tap again to confirm, then clears the pending changes, so the next script only carries newer edits.

### What the script does

The script applies only what you changed:

- unticked songs are removed;
- newly ticked songs are added at the end, keeping the existing order;
- a renamed playlist is renamed in Music.

It finds each song by its persistent ID, so it works for streaming Apple Music songs as well as local files. Anything already done is skipped, so scripts made on different devices can be run in any order, and running one twice is harmless.

It finishes with a dialog listing, for each playlist, how many songs were added and removed. It also lists any song it couldn't find in your Music library, with the title, artist and album it looked for.

### Edits and Undo

- **Undo** reverses the last change: ticks, renames, adding a song by hand, opening or closing a playlist, or Mark as applied.
- Loading a newer library file keeps your unapplied edits on top of any changes made elsewhere (in the Music app, or by a script). Your edits that the file shows as done are no longer pending, and Crate says so.
- A playlist started in Crate is connected to the real one once a loaded file has a playlist of that name (the one the script created, or an existing one the script added to).
- The tree's **Changes** filter highlights added and removed songs in place.

### Songs that aren't in the library file yet

A song bought or added after the export (say, bought on the phone) can be added by hand.

- **Adding:** use **Add a song that isn't here…** in the library menu, or the link that appears when a search finds nothing. The panel searches Apple's catalog (the iTunes Search API, through the site's `/search`; see Hosting), or takes a typed title, artist and album. Each result says **Add to “<open playlist>”**, or **In “<open playlist>” ✓** if it's already ticked there. Adding puts the song in the tree, marked **hand-added** (✎ on a phone), and ticks it in the open playlist. If Crate already has the song, it just ticks it.
- **Storing:** hand-added songs are kept separately from the library, under the IndexedDB key `extras`, with a made-up persistent ID (`itunes:<trackId>` or `hand:<random>`). That way they survive loading a new library file. The panel lists them, each with a **Remove** button.
- **Applying:** with no real persistent ID, the script finds them by title, artist and album (`findHandSong`). The catalog's details can differ slightly from your copy (a live album's artist or title, say). So if the exact match fails, it tries looser ones that keep the title:
  1. title and album;
  2. title and artist;
  3. the title and album without a trailing "(Live)", "[Remastered]" or " - Single".

  A song found the looser way is listed in the dialog as a close match to check.
- **Switching:** when a loaded library file has the song, Crate finds it the same way (exact match first, then the looser ones), switches to that copy, moves your ticks over and drops the hand-added one. It names the song it switched to when the details differed.

### One live tab

Only one Crate tab is live at a time, because two tabs editing at once would overwrite each other's saved edits (and a page can't close tabs it didn't open). Each tab announces itself over a `BroadcastChannel` when it's opened or used. Any other Crate tab then:

1. saves its pending edit;
2. stops saving;
3. shows **Crate continued in another tab**, with a **Use this tab** button that reloads it with the latest edits.

### Keeping the phone in sync

With **Then save an updated Library.xml to iCloud Drive › Crate** ticked (the default), each script finishes by writing the library (songs and playlists) to `iCloud Drive/Crate/Library.xml`. It uses the same format as Music's own export, since Music has no scriptable Export Library. Load that file in Crate on the phone (or on the Mac, from Mark as applied): what the script applied shows as done, and edits not yet run stay pending.

The playlists themselves reach the phone's Music app:

- automatically, through **Sync Library** (Apple Music or iTunes Match);
- or, without a subscription, by syncing the iPhone with the Mac in Finder (by cable, or over Wi-Fi once **Show this iPhone when on Wi-Fi** is ticked).

The export also records each song's iCloud status. Crate marks songs iCloud won't store (duplicate, ineligible and so on) with **won't sync**. It warns in the library menu, the playlist list and Review & apply when a playlist contains one, because such a playlist won't reach your other devices.

## Files

- [`site/index.html`](site/index.html): the whole app (HTML, CSS and JavaScript in one file).
- `site/icon.svg`, `site/apple-touch-icon.png`: the icons.
- [`infra/site.yml`](infra/site.yml) and [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml): hosting and deployment (below).

## Hosting

`infra/site.yml` is a CloudFormation stack that creates:

- a private S3 bucket
- a CloudFront distribution (HTTPS, reads the bucket through Origin Access Control)
- an ACM certificate for `crate.ramakocherlakota.net`, validated automatically through Route 53
- Route 53 A/AAAA alias records pointing at CloudFront
- a second CloudFront origin and cache behaviour that pass `/search` on to Apple's catalog search (below)
- an IAM role that GitHub Actions on `main` assumes via OIDC (no stored AWS keys)

The `/search` behaviour forwards requests to Apple's catalog search (`itunes.apple.com/search`), caching results for a day. iPhones are turned away when they ask Apple directly, so Crate's song previews and **Add a song** ask `/search` on Crate's own site first, falling back to asking Apple directly where that isn't set up.

### One-time setup

```sh
# Find the hosted zone ID for ramakocherlakota.net
aws route53 list-hosted-zones-by-name --dns-name ramakocherlakota.net \
  --query 'HostedZones[0].Id' --output text      # -> /hostedzone/Z123... (use the Z123... part)

# Create the stack (must be us-east-1). Takes ~5-15 minutes while the cert validates
# and CloudFront deploys. If your account already has the GitHub OIDC provider,
# add CreateOidcProvider=false.
aws cloudformation deploy --region us-east-1 \
  --stack-name crate-playlist-builder \
  --template-file infra/site.yml \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides HostedZoneId=Z123...

# Read the outputs
aws cloudformation describe-stacks --region us-east-1 --stack-name crate-playlist-builder \
  --query 'Stacks[0].Outputs' --output table
```

Then set three **repository variables** (Settings → Secrets and variables → Actions → Variables), or with the GitHub CLI:

```sh
gh variable set AWS_ROLE_ARN --body "<DeployRoleArn>"
gh variable set S3_BUCKET --body "<BucketName>"
gh variable set CLOUDFRONT_DISTRIBUTION_ID --body "<DistributionId>"
```

To change the stack later (for example, after editing `infra/site.yml`), run the same `aws cloudformation deploy` command. `HostedZoneId` and any other parameters you set before keep their values, so you can leave out `--parameter-overrides`. GitHub's deploys only update the files in the bucket, not the stack.

### Deploys

Every push to `main` that touches `site/` runs `.github/workflows/deploy.yml`, which syncs `site/` to the bucket and invalidates the CloudFront cache. You can also run it by hand from the Actions tab.
