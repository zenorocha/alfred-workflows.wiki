So do you want more?

## Code Editors

* TODO: [Textmate 2](https://github.com/franzheidl/alfred-workflows/tree/master/open-with-textmate-2)
* TODO: [Sublime Text 2](https://github.com/franzheidl/alfred-workflows/tree/master/open-with-sublime-text-2)
* TODO: [Chocolat](https://github.com/franzheidl/alfred-workflows/tree/master/open-with-chocolat)

## Code Documentation

* TODO: [DevDoctor](http://wemakeawesomesh.it/alfred-dev-doctor/)

## Continuous Integration

### [Jenkins](https://github.com/jeroenseegers/alfred-jenkins-workflow) (2.0) ~ [Download](https://github.com/jeroenseegers/alfred-jenkins-workflow/raw/master/Jenkins.alfredworkflow)

Show you Jenkins builds and their status ~ *by [@jeroenseegers](https://github.com/jeroenseegers).*

P.S.: After adding it to your workflow collection, be sure to set the correct URL to your Jenkins CI instance by double-clicking the `Script Filter` and replacing `URL_TO_YOUR_JENKINS_INSTANCE` with the actual URL of your Jenkins CI instance. If your Jenkins instance requires authentication, just set the url to `http://USERNAME:PASSWORD@url_to_your_instance.com/`.

> Keywords: `jenkins status`.

![Jenkins Workflow](http://f.cl.ly/items/18320B1U3x0K0Y3G1U2w/alfred-jenkins.png)

## FTP

### [Filezilla](https://github.com/jeffmagill/alfred-open-in-filezilla) (1.0) ~ [Download](https://github.com/jeffmagill/alfred-open-in-filezilla/raw/master/Open-in-Filezilla.alfredworkflow)

Get an instant list of your Filezilla favorites and connect to them ~ *by [@jeffmagill](https://github.com/jeffmagill).*

> Keywords: `fz`.

![Filezilla Workflow](http://f.cl.ly/items/0F2c3d1a1j1d3T2l1E3f/alfred-fz.png)

### [Transmit](http://www.alfredforum.com/topic/2185-transmit-favorites-workflow-works-with-mas-version/) (1.0) ~ [Download](http://db.tt/fxQguT0X)

Get an instant list of your Transmit favorites ~ *by [Jefferson](http://www.alfredforum.com/topic/2185-transmit-favorites-workflow-works-with-mas-version/).*

> Keywords: `ftp`.

![Transmit Workflow](http://f.cl.ly/items/393v3q1T3G2C2s333X2l/transmit-workflow.png)

## Operation System

* TODO: [Folder](http://www.alfredforum.com/topic/995-find-folder-%E2%80%94%C2%A0search-by-folder-name-workflow/)
* TODO: [Clear DNS](http://randomerrata.com/post/49934511898/clear-dns-cache)

### [Toggle Desktop Icons](http://www.alfredforum.com/topic/1923-toggle-desktop-icons-visibility/) (1.0) ~ [Download](http://cl.ly/OEG8/download/Show%3AHide%20Desktop%20Icons.alfredworkflow)

Show / Hide Desktop Icons ~ *by [Edwin Allan](http://www.alfredforum.com/topic/1923-toggle-desktop-icons-visibility/).*

> Keywords: `toggleicons`

![Toggle Icons Workflow](http://d.pr/i/JPyh+)

### [IPinfo](http://www.alfredforum.com/topic/3157-ipinfo-workflow-ip-address-geolocation-hostname-network-provider/) (1.0) ~ [Download](https://www.dropbox.com/s/eozqq3vqi2akpyg/ipinfo.alfredworkflow)

Get information about your own IP address, or look up details for another IP. Information includes the IP itself, network owner, hostname, and geolocation.

![screenshot](https://f.cloud.github.com/assets/26079/1206912/5e7d318c-25a2-11e3-8feb-2b5d09d88728.png)

> Keywords: `ip`.

## Virtual Machines

* TODO: [VirtualBox](https://github.com/willfarrell/alfred-workflows)
* TODO: [VMWare](https://github.com/ctwise/alfred-workflows)

## Messaging

### [GIF+Dropbox+Alfred+Cloudapp Workflow](https://github.com/themanro/gif-dropbox-cloudapp-alfred) (1.0) ~ [Download](https://github.com/themanro/gif-dropbox-cloudapp-alfred)
Quickly share locally saved gif via short url. ~ *by [Jonnie Hallman](http://destroytoday.com).* *& [Roman Rusinov](http://themanro.com).*

> Keywords: `gif`

![screenshot](https://f.cloud.github.com/assets/2836170/1213776/41e0a66a-2630-11e3-920b-b2ccf64a16d7.png)

## Git Client 

* TODO: [SourceTree](https://github.com/zhaocai/alfred2-sourcetree-workflow)
* TODO: [Tower](https://github.com/cjlucas/tower-alfred-workflow)

## Issue Management Systems

### [Liferay Jira](https://github.com/zenorocha/alfred-liferay-jira) (1.0) ~ [Download](https://github.com/zenorocha/alfred-liferay-jira/blob/master/liferay-jira.alfredworkflow?raw=true)

Open [Liferay's Jira](https://issues.liferay.com/) tickets in the browser ~ *by [@zenorocha](https://github.com/zenorocha/).*

> Keywords: `aui`, `lps`, `mob`.

![LPS Workflow](http://f.cl.ly/items/1j3z3o1R3z282k2u1Q37/alfred-lps.png)
![AUI Workflow](http://f.cl.ly/items/0C3i0q033M300n0p1o3Z/alfred-aui.png)
![Mobile Workflow](http://f.cl.ly/items/2E411H401A2q0N2S0E26/alfred-mob.png)

### [Sprintly](https://github.com/samrayner/Sprintly-for-Alfred) (1.0.1) ~ [Download](https://github.com/samrayner/Sprintly-for-Alfred/releases)

An Alfred 2 Workflow for managing Sprint.ly products.

{foo} = required argument   
_{bar}_ = optional argument

**sly product _{filter}_** - List products, `return` to switch active product, `alt+return` to view in browser

**sly list {status} _{@name}_ _{filter}_** - List items (optionally filtered by person), `return` to view in browser

**sly start _{filter}_** - List Backlog items, `return` to move item to Current, `alt+return` to view in browser. Also copies a `git branch` command for the item to the clipboard and starts a [TicToc][] task if TicToc is running.

**sly finish _{filter}_** - List Current items, `return` to move item to Completed, `alt+return` to view in browser. Also stops the TicToc task for the item if one was started.

**sly new {type} _{size}_ {title} _{#tag}_ _{@name}_** - Add a new item to Backlog (hit `return` when done)

**sly item #{id}** - Preview an item by ID, `return` to view in browser

![List Items](http://i.imgur.com/cYCxHnH.jpg)
![Create Stories](http://i.imgur.com/fJjuJxS.jpg)

## Do you want even more?

Plenty more workflows at the actual site: http://www.alfredforum.com/forum/3-share-your-workflows/