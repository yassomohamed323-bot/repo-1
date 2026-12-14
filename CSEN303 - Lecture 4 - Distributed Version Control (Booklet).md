SOF T WA RE ENGI NEER I NG · CSE N 30 3 

##### **Lecture 4 Distributed Version Control (Git & GitHub)** 

Mol5as el lecture + shar7 kol command b mesal 7a2ee2y + el CLI exercise metnaffez 5atwa b 5atwa + tamreen bel egabat 

|**1**|Leh version control aslan?|
|---|---|
|**2**|Centralized vs Distributed, w Git vs GitHub|
|**3**|Some terms (slide 7) + kalemat zyada lazem te3rafha|
|**4**|El 4 amaken: working directory, staging, local repo, remote|
|**5**|GitHub online: account, repo, README, commit, add file|
|**6**|Branches: el rasma, el rules, w el pull request|
|**7**|Clone: el 10 5atawat + add, commit, push|
|**8**|Fork: upstream vs origin|
|**9**|Remote repositories: push, fetch, pull|
|**10**|Install & configure git|
|**11**|CLI exercise (slides 45-47) metnaffez b el output|
|**12**|git & VS Code|
|**13**|Mola7zat 3ala el lecture|
|**14**|Cheat sheet f safha + tamreen bel egabat|



###### **Eng. Mahmoud Hassan** 

**Eng. Mahmoud Hassan** 

**01154161567** 

**1** 

###### **Leh version control aslan? (slides 2-4)** 

Ta5ayyal enak bete3mel project lewa7dak men gheir ay tool. Ba3d shwaya el folder yeb2a shaklo keda: 

```
project_final.zip
project_final_v2.zip
project_final_v2_FIXED.zip
project_final_v2_FIXED_akher_marra_wallahi.zip
```

W law enta f team mn 5 (backend, frontend, DB admin...) el moshkela akbar: meen 3'ayyar el file da? Emta? Leh? W law etnein 3addalo nafs el file f nafs el wa2t, meen el sa7? Da bezabt elly slide 2 beyeoolo: **"Developers rarely work alone"** . 

**Version Control System (VCS)** : tool betsagel **kol ta3deel** 7asal f el files bta3et el project: meen 3amalo, emta, w leh (b message). W te2dar terga3 le ay version adeema f ay wa2t. 

###### **Slide 2** 

"Every change by every contributor must be tracked and controlled to enable **collaboration** , **accountability** and **version management** ." Eh ma3na el 3 kalemat dol? 

###### **<u>Solution</u>** 

|**Kelma**|**Ma3naha bel basata**|**Mesal**|
|---|---|---|
|**Collaboration**|aktar men 7ad yeshta3'al 3ala nafs el project f nafs|Ahmed f el login w Sara f el|
||el wa2t men gheir ma 7ad yemsa7 sho3'l el tany.|payment f nafs el yom.|
|**Accountability**|kol ta3deel leeh**sa7eb**ma3roof (esmo + email +<br>wa2t). Law 7aga bazet ne3raf mneen gat.|"el bug da dakhal f commit<br>Omar yom el 7ad".|
|**Version**<br>**management**|kol version mtsagela, fa terga3 le ay wa7da aw<br>tekammel men 3andaha.|version 1.2 kanet sha3'ala,<br>nerga3laha.|



###### **Mazaya** **<u>el VCS (slide 4)</u>** 

**Keep track of changes:** kol ta3deel mtsagel (el history). 

**Easy to recover older versions:** law 3amalt 3'alta terga3 le a5er version sa7 f sanya. 

- **Makes collaboration easier:** kol wa7ed beyeshta3'al 3ala nos5eto w ba3dein bendmoj (merge). 

- **Critical tool + social coding:** el VCS (w GitHub) beykhalli naas mesh ye3rafo ba3d yeshta3'alo m3 ba3d (open source). 

**Mesh lel developers bas:** slide 4 bet2ool en DevOps, Data Scientists, Data Engineers, w kaman naas mesh programmers (course content, legal cases, kotob, w 7atta wasafat akl!) beyesta5demo version control. Ay 7aga text beteteghayyar m3 el wa2t ynfa3 yet3amalha track. 

###### **Centralized vs Distributed, w Git vs GitHub (slides 3, 5)** 

El lecture esmaha **Distributed** version control. Fa lazem nefham el 3aks: **Centralized** . 

**Eng. Mahmoud Hassan** 

**01154161567** 

**2** 



<!-- Start of picture text -->
Centralized (zay SVN) Distributed (zay Git)<br>Server: el history kollo GitHub (remote)<br>files bas files bas files bas<br>(mafeesh history) (mafeesh history) (mafeesh history)<br>history kamel history kamel history kamel<br>server we23 = kollo we23 kol wa7ed m3ah nos5a kamla<br><!-- End of picture text -->

|**Centralized VCS (CVCS)**|**Distributed VCS (DVCS)**|
|---|---|
|feeh**server wa7ed**3aleeh el history kollo. Enta<br>i|**kol developer**3ando nos5a kamla men el repo<br>bel|
|3andak a5er nos5a men el files bas.|history kollo 3ala gehazo.|
|3ashan te3mel commit lazem tekoon**connected**bel|te2dar te3mel commit, branch, log**offline**; bas el|
|server.|**l**<br>push/pull mo7tageen internet.|
|law el server we2e3 aw etmasa7: el history ra7.|law GitHub we2e3: ay nos5a 3and ay developer<br>feeha kol 7aga.|
|_Mesal: SVN, CVS_|_Mesal: Git, Mercurial_|



###### **Slide 5** 

"Git is a distributed version control system" — ya3ni eh "distributed" f el gomla di? 

###### **<u>Solution</u>** 

Ya3ni el users f ay 7etta f el 3alam **3andohom copy men el project 3ala gehazhom** . Kol wa7ed beyeshta3'al 3ala nos5eto, w lama yekhallas **bey-sync** nos5eto m3 **remote server** (zay GitHub) 3ashan el ba2y yeshofo sho3'lo. Ya3ni el "repo" mesh f makan wa7ed: howa mewazza3 3ala kol el agheza. 

###### **<u>Git vs GitHub (mesh nafs el 7aga!)</u>** 

||**Git**|**GitHub**|
|---|---|---|
|**Howa eh**|el**tool**nafsaha (program) elly<br>betsagel el versions.|**website**(platform) bey-host Git repos online.|
|**Fen**|3ala gehazak (local).|3al internet (remote).|
|**Bey3mel eh**|init, add, commit, branch, merge,<br>log...|bey5azzen el repo + pull requests, issues, forks,<br>review, profile lel developer.|
|**Tashbeeh**|el kamera elly betsawwar.|Instagram elly bet-share 3aleih el sowar.|



W te2dar testa5dem GitHub men **web interface** (el browser, zay part 5 f el booklet) aw men el **CLI** (terminal, zay part 10-11). Slide 5 bet2ool kaman: "employers expect to see your GitHub": el GitHub profile bta3ak howa el CV bta3ak ka software engineer. 

_Feeh platforms tanya ketir zay GitLab w Bitbucket, bas Git + GitHub homma el ashhar._ 

**Eng. Mahmoud Hassan** 

**01154161567** 

**3** 

###### **Some terms (slide 7)** 

|**Term**|**El ta3reef (slide)**|**Bel basata + mesal**|
|---|---|---|
|**SSH protocol**|method for secure remote login from one<br>computer to another|tari2a**amna (encrypted)**gehazak yekallem<br>beeha server. M3 GitHub: te3mel SSH key<br>marra wa7da, w ba3d keda tepush men gheir<br>ma tekteb password kol marra. (El tany:<br>HTTPS + token.)|
|**Repository (repo)**|contains your project folders that are set<br>up for version control|el folder bta3 el project**+**el history bta3o<br>(folder makhfi esmo<br>`.git` ). Mesal: repo<br>`helloworld`.|
|**Working**<br>**directory**|the files and subdirectories on your<br>computer associated with a Git repo|el files elly enta shayefha w bet-edit-ha<br>fe3lan 3ala gehazak (mesh el history).|
|**Clone**|a copy of the repository that is in sync with<br>GitHub repository|nos5a men el repo**3ala gehazak**. Bet-sync-<br>ha m3 GitHub b pull w push (<br>mesh<br>lewa7daha).|
|**Fork**|a copy of a repository that forms the base<br>for a new project|nos5a men repo 7ad tany**f account el**<br>**GitHub bta3ak**(online). Te3addel feeha zay<br>ma enta 3ayez men gheir ma tela2 el asl.|
|**Pull request (PR)**|the way you request that someone reviews<br>and approves your changes before they<br>become final|"law sama7t, shoof ta3deelaty w dmoj-ha". El<br>maintainer bey-review, ye3allla2, w ba3dein<br>y-merge.|



**Kalemat zyada** mesh f slide 7 bas el lecture betesta5demha tool el wa2t: 

|**Term**|**Ma3naha**|
|---|---|
|**Commit**|"snapshot" (soora) lel project f la7za mo3ayana + message. Kol commit leeh**id**zay<br>`7e89506` . Zay "save point" f game.|
|**Staging area**|"el 3arabeya" elly bet-7ott feeha el files elly 3ayez te-commit-ha. Enta bte5tar:<br>`git add`.|
|**Branch**|5att sho3'l monfasel. Te3addel feeh men gheir ma tela2 el main (part 6).|
|**HEAD**|pointer beyeshawer 3ala "enta fen delwa2ty" (a5er commit f el branch elly enta feeh).|
|**Merge**|damg ta3deelat branch f branch tany.|
|**Remote**|repo mawgood f makan tany (GitHub). Esmo el default<br>`origin` .|
|**Push / Pull /**|push = ab3at commits-y lel remote. pull/fetch = hat el gedeed men el remote (part 9).|
|**Fetch**||



**Eng. Mahmoud Hassan** 

**01154161567** 

**4** 

### **Slide 7** <mark>1</mark> 

"When starting out with a new repository, you only need create it once: either locally, and then push to GitHub, or by cloning an existing repository from GitHub." Eh el 2 toro2? 

###### **<u>Solution</u>** 



<!-- Start of picture text -->
Tari2a 1: local el awel Tari2a 2: GitHub el awel<br>$ git init # e3mel el repo men GitHub (GUI)<br>$ git add . $ git clone URL<br>$ git commit -m "first commit" # kammel sho3'l gowa el folder<br>$ git remote add origin URL<br>$ git push -u origin master<br><!-- End of picture text -->



<!-- Start of picture text -->
Tari2a 1: local el awel Tari2a 2: GitHub el awel<br>$ git init # e3mel el repo men GitHub (GUI)<br>$ git add . $ git clone URL<br>$ git commit -m "first commit" # kammel sho3'l gowa el folder<br>$ git remote add origin URL<br>$ git push -u origin master<br><!-- End of picture text -->

El fekra: el repo **byetla2 marra wa7da bas** . Ma-te3melsh <mark>`git init`</mark> gowa folder enta 3amelo clone (howa aslan repo). 

###### **El 4 amaken (ahamm rasma f el lecture)** <u>O</u> 

Kol command f Git bet-na2al el ta3deelat men makan le makan. Law fehemt el rasma di, kol el commands hatb2a sahla: 



<!-- Start of picture text -->
Gehazak (local) - mesh mo7tag internet Online (remote)<br>git add git commit git push<br>Working Staging Area Local Repo Remote Repo<br>Directory (index) (.git) 4 (GitHub)<br>el files elly btektebha gahza lel commit kol el history 3andak nos5a online lel team<br>git fetch: remote<br>git checkout / git merge (el history yetla3 3al files) →  local repo bas<br>git pull = git fetch + git merge<br>git clone (awel marra bas): yensa5 el remote kollo 3and gehazak<br><!-- End of picture text -->

|**Makan**|**Feeh eh**|
|---|---|
|**Working Directory**|el files el 3adeya elly enta betkteb feeha. Ay ta3deel hena lessa<br>mesh mtsagel.|
|**Staging Area**|ta3deelat enta e5tartaha b<br>`git add` 3ashan tedkhol el commit el gay. Mawgooda**3ala**<br>**gehazak**(gowa<br>`.git`).|
|**Local Repo**|kol el commits (el history).<br>`git commit`bey-akhod el staging w ye3mel menha commit<br>hena.|
|**Remote Repo**|nos5a online (GitHub).<br>`git push` beyeb3at commits-ak,<br>`git fetch/pull` beygeeb<br>commits el naas.|



**Eng. Mahmoud Hassan** 

**01154161567** 

**5** 

**Tashbeeh el shan7a:** working directory = el 7agat 3ala el sereer. <mark>`git add`</mark> = te7otaha f el kartona. <mark>`git commit`</mark> = te2fel el kartona w tekteb 3aleiha label ("style.css added"). <mark>`git push`</mark> = teb3at el kartona bel shan7 lel GitHub. Ma te2darsh teb3at kartona lessa ma2falthash! 

**3'alta mashhoora:** "3amalt commit ya3ni el sho3'l 3ala GitHub". **La2** . El commit local bas. Mafeesh 7aga betrou7 GitHub 3'eir b <mark>`git push`</mark> . 

###### **GitHub repo online (slides 9-16)** 

Awel goz2 f el lecture kollo men el **browser** , men gheir terminal. El 5atawat: 

###### **<u>5.1 Create account, verify your email (slide 9)</u>** 

Ted5ol github.com → Sign up → email + password + username. GitHub beyeb3at **launch code** (8 arqam) 3al email, tekttebo 3ashan te-verify. E5tar username mo7taram (esmak masalan) 3ashan da elly el sherka hatshofo. 

###### **<u>5.2 New repository (slides 10-11)</u>** 

Men el Dashboard: zorar **+** fo2 → **New repository** (aw zorar "Create repository" 3al shemal). Ba3d keda el form, b nafs tarteeb el arqam elly f slide 11: 



<!-- Start of picture text -->
Create a new repository<br>Owner * Repository name *<br>jzee123 / helloworld 1<br>Description (optional)<br>testing my first repository 2<br>● Public: ay 7ad ye2dar yeshoofo 3<br>O Private: enta w elly te5tarhom bas<br>■ Add a README file ● 4<br>.gitignore: None · License: None<br>5 Create repository<br><!-- End of picture text -->

- **1 Repository name** : esm 2osayar men gheir 

- masafat (helloworld). 

- **2 Description** : gomla btewsef el project 

- (optional). 

- **3 Public** (ay 7ad yeshoof, enta bte5tar meen 

- ye-commit) aw **Private** . 

- **4 Add a README file** : 3allem 3aleiha 3ashan el 

- repo yebda2 b file (mesh fady). 

- **5 Create repository** . 

_.gitignore = list b files Git yetgahelha (zay node_modules, passwords). License = mawafa2a 3ala esta5dam el code. Etnein optional._ 

###### **<u>5.3 El repo page (slide 12)</u>** 

Ba3d el create hatla2y: tabs fo2 ( **Code, Issues, Pull requests, Actions, Settings...** ), zorar el branch **main** w "1 branch", w file **README.md** gamboh commit message **"Initial commit"** . W feeh **pencil (edit)** 3ashan te3addel el README men el browser. 

###### **~~Slide 13~~** 

README files typically include information on what? 

###### **<u>Solution</u>** 

|**El README bey2ool**|**Mesal le project ClinicGo**|
|---|---|
|What the project does|ClinicGo app le 7agz ma3ad el doctor online.|



**Eng. Mahmoud Hassan** 

**01154161567** 

**6** 

|Why the project is useful|bet-wafar el wa2t: mafeesh tabor f el 3eyada.|
|---|---|
|How users can get started|`git clone ...`w ba3dein<br>`npm install` w<br>`npm start`.|
|Where users can get help|efta7 Issue f el repo aw ab3at email.|
|Who maintains and contributes|esm el team + link le CONTRIBUTING.md.|
|El file esmo**.md**=**Markdown**:<br>`#`|`title`= 3enwan kbeer,<br>`- item`= list. Law 7atteito f el**root**(aw<br>i|
|i<br>folder<br>`docs`aw<br>`.github`), GitHub|<br>beyezharo lewa7do ta7t list el files le ay 7ad yezoor el repo.|



###### **<u>5.4 Commit changes (slide 14)</u>** 

Ba3d ma te3addel el README w tedoos **Commit changes...** yetla3lak dialog: 

- **Commit message** (mohem): GitHub bey-ekteb "Update README.md" lewa7do, bas a7san tekteb enta 3amalt eh. 

- **Extended description** : tafaseel zyada (optional). 

- **Commit directly to the main branch** — aw — **Create a new branch for this commit and start a pull request** (el tari2a el a7san f team, part 6). 

**Commit message kwayesa:** amr 2osayar bey2ool eh elly et3amal: "Add login button", "Fix total price bug". Mesh "update", "asdf", "final". 

###### **<u>5.5 Add a file (slides 15-16)</u>** 

<mark>`index.html`</mark> → tekteb el content → **Add file** → **Create new file** (aw Upload files) → esm el file **Commit changes** . F slide 16 el file ba2a mawgood f el list, w gambo **a5er commit message** ("Create index.html") w **emta** et-add (now / 9 hours ago). Kol file f GitHub mktoob gambo a5er commit 3'ayyaro. 

###### 

###### **Branches (slides 17-24)** 

Ta5ayyal el app sha3'al 3and el clients (master). Enta 3ayez tdeef feature gedeeda, bas lessa feeha bugs. Law 3addelt f master 3la tool, el app el sha3'al hayboz. El 7al: **branch** . 



<!-- Start of picture text -->
Master tip Merge commit (ba3d el PR)<br>v0.1<br>Hotfix<br>master<br>create branch<br>Pull Request<br>commit changes<br>+ merge<br>New Feature<br>Branch tip<br><!-- End of picture text -->

**~~Slide 18~~** ~~<mark>1</mark>~~ 

E2ra el rasma: eh elly 7asal bel tarteeb? 

**Eng. Mahmoud Hassan** 

**01154161567** 

**7** 

###### **<u>Solution</u>** 

1. Master beyebda2 b **v0.1** (awel commit). 

2. Men tany commit, 3amalna **New Branch** (el a5dar) 3ashan "New Feature". El branch beyebda2 nos5a bezabt men master f el la7za di. 

3. Ta7t: **Commit changes** 3al branch (2 commits). Master **mesh beyet2asar** . 

4. F nafs el wa2t fo2: feeh **Hotfix** (ta3deel sare3 le bug) et3amal 3ala master. Fa el commit da ba2a el **Master Tip** (a5er commit f master). 

5. **Branch Tip** = a5er commit f el branch. 

6. Lama el feature 5elset: **Pull Request** → review → merge. El merge 3amal **New Merge Commit** 3ala master feeh el feature + el hotfix ma3 ba3d. 

###### **Slide 19** 

Branch rules: eh el 6 no2at? 

###### **<u>Solution</u>** 

|**El slide**|**Ya3ni eh**|
|---|---|
|All files in GitHub are stored on a branch.|mafeesh file "barra" ay branch. Dayman enta wa2ef 3ala<br>branch.|
|The master branch stores the deployable<br>version.|master = el nos5a el**sleema**elly ynfa3 tenzel lel users.|
|Master is created by default, but any branch<br>can be the main one.|GitHub delwa2ty beysameeh**main**, w te2dar t3'ayyar el<br>default men Settings.|
|When you plan to change things, create a<br>new branch with a descriptive name.|esm beywasaf:<br>`feature-login` ,<br>`fix-cart-total`.Mesh<br>`test2` .|
|The new branch starts as an exact copy of<br>the original branch.|feeh nafs el files bezabt f la7zet el create.|
|When the branch is merged, it should be<br>deleted.|el sho3'l ba2a f main, fa el branch mabaash leeh lazma. El<br>commits<br>mesh betetmese7, el esm bas.|



###### **Branch + Pull request men el** **<u>GUI (slides 20-23)</u>** 

|**Edit + commit**|**Compare &**|**Create**|**Merge**|**Confirm**|**Delete**|
|---|---|---|---|---|---|
|**3ala Feature-1**|**pull request**|**pull request**|**pull request**|**i**<br>**merge**|**branch**|



1. **Slide 20:** dos 3ala zorar **main** → ekteb <mark>`Feature-1`</mark> → **Create branch: Feature-1 from main** . Ba2a feeh "2 branches", w GitHub bey2ool **"This branch is up to date with main"** (nafs el files, zay ma el slide bet2ool: "remember there are readme, index file in here"). 

2. **Slide 21:** w enta 3ala Feature-1, edit <mark>`index.html` :</mark> kan 3 sotoor, ba2a 11 satr HTML. **Commit changes** . Lw rege3t main hatla2y el file lessa 3 sotoor. 

3. **Slide 22:** GitHub bey2ool **"Feature-1 had recent pushes"** w **"This branch is 2 commits ahead of main"** (feeh 2 commits f Feature-1 mesh f main). Dos **Compare & pull request** . Hatshoof el 

**Eng. Mahmoud Hassan** 

**01154161567** 

**8** 

**diff** : el sotoor el **5adra b +** et-dafet, w el **7amra b −** etshalet ( <mark>`- hello world`</mark> / <mark>`+ hello world....`</mark> = satr et3addel). 

4. **Slide 23:** base: **main** ← compare: **Feature-1** , w GitHub bey2ool **"Able to merge"** . Ekteb title ("Feature 1 Pull request") → **Create pull request** . El PR (#1) yefdal **Open** l7ad ma 7ad y-review. Lama yeb2a "This branch has no conflicts" → **Merge pull request** → **Confirm merge** . 

5. Ba3d el merge: **Delete branch** (rule slide 19). Slide 24 = nafs rasmet el branches tany 3ashan tetrabat bel 5atawat di. 

**Law fe "conflict"?** Law etnein 3addalo nafs el satr f nafs el file f 2 branches, Git mesh 3aref ya5od <mark>`<<<<<<<`</mark> ... <mark>`=======`</mark> ... anhy wa7da, fa beyo2af w ye2ool "conflict". Enta tefta7 el file, tla2y <mark>`>>>>>>>` ,</mark> te5tar el sa7, tems7 el 3alamat, w te-commit. (Mesh f el slides, bas hat2abelha awel ma teshta3'al f team.) 

###### **Clone (slides 25-30)** 

**Clone** : enta te3mel **copy men repository 3ala gehazak** . El copy di w el remote ynfa3 yetsa77abo (sync) ben el makaneen. El remote elly 3amalt menno clone esmo **origin** . 

###### **~~Slide 26 (activity)~~** 

EX: A new developer joins the team to collaborate on the project. Use <mark>`git <command>` :</mark> e2ra el rasma w ekteb el command bta3 kol 5atwa. 

###### **<u>Solution</u>** 



<!-- Start of picture text -->
Origin (GitHub)<br>1 clone 10 pull<br>6 fetch<br>9 push<br>5 push (+ PR)<br>New Developer Reviewer / Maintainer Developer<br>2 branch · 3 add · 4 commit 7 diff · 8 checkout, merge branch, push ...<br><!-- End of picture text -->

|**#**|**Meen**|**Command**|**Bey3mel eh**|
|---|---|---|---|
|1|New developer|`git clone URL`|yensa5 el repo men origin 3ala gehazo<br>(awel marra bas).|
|2|New developer|`git checkout -b feature-x`|branch gedeed yeshta3'al feeh men gheir<br>ma yela2 main.|
|3|New developer|`git add .`|yee7ott el ta3deelat f el staging.|
|4|New developer|`git commit -m "msg"`|yesagel commit f el local repo.|



**Eng. Mahmoud Hassan** 

**01154161567** 

**9** 

|5|New developer|`git push -u origin feature-x`|yeb3at el branch le GitHub, w (optionally)<br>yefta7**pull request**.|
|---|---|---|---|
|6|Reviewer|`git fetch`|ygeeb el branch el gedeed men origin<br>men<br>gheir ma y3'ayyar files-o.|
|7|Reviewer|`git diff main`<br>`origin/feature-x`|yeshoof el far2 (eh elly et3addel) w y-<br>review.|
|8|Reviewer|`git checkout main`<br>`git merge origin/feature-x`|yerga3 main w ydmoj el feature feeh.|
|9|Reviewer|`git push`|yeb3at main el gedeed le origin.|
|10|Developer tany|`git pull`|ygeeb main el gedeed w ydmojo 3ando, w<br>ykammel sho3'lo (branch, push...).|



**El fekra:** mafeesh 7ad beyeshta3'al 3ala GitHub mobashratan. Kol wa7ed 3ando **local repo** , w **origin** howa "no2tet el le2a2" elly kollo beyb3at lyha w yesta2bel menha. 

###### **<u>git clone 3amaleyan (slide 28)</u>** 

Men safhet el repo: zorar **<> Code** el a5dar → tab **HTTPS** → copy el URL (aw "Download ZIP" bas da mesh clone: mafeehoosh history w mesh marboot b GitHub). F el terminal: 

```
$ cd Downloads
$ md myClonedProject  # (mkdir f Git Bash / Linux)
$ cd myClonedProject
$ git clone https://github.com/jzee123/helloworld.git
Cloning into 'helloworld'...
remote: Enumerating objects: 16, done.
remote: Counting objects: 100% (16/16), done.
Receiving objects: 100% (16/16), 4.16 KiB | 4.16 MiB/s, done.
```

Git 3amal folder <mark>`helloworld`</mark> gowah <mark>`README.md`</mark> w <mark>`index.html`</mark> (w <mark>`.git`</mark> makhfi). F slide 28 el developer 3amal file gedeed <mark>`style.css`</mark> gowa el folder: da lessa **untracked** (Git shayfo bas mesh betsageloh). 

###### **Add,** **<u>commit, push (slides 29-30)</u>** 

```
$ cd ./helloworld
```

```
$ git add style.css  # aw git add .  /  git add *
```

```
$ git commit -m "style.css added"
[main 7e89506] style.css added
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 style.css
```

|**Satr el output**|**Ma3nah**|
|---|---|
|`[main 7e89506]`|el commit et3amal 3ala branch**main**, w el id bta3o**7e89506**(awel 7<br>7roof men el hash).|
|`1 file changed, 0 insertions(+),`|file wa7ed dakhal; 0 sotoor la2en style.css**fady**.|
|`0 deletions(-)`||
|`create mode 100644 style.css`|file**gedeed**(100644 = file 3adi mesh executable).|



**Eng. Mahmoud Hassan** 

**01154161567** 

**10** 

```
$ git push
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Writing objects: 100% (3/3), 314 bytes | 314.00 KiB/s, done.
To https://github.com/jzee123/helloworld.git
   99d1dc6..7e89506  main -> main
```

<mark>`99d1dc6..7e89506 main -> main`</mark> = main 3ala GitHub kan wa2ef 3and 99d1dc6, w delwa2ty et7arrak le 7e89506 (el commit bta3ak). **Check the online repo:** f slide 30 <mark>`style.css`</mark> zahar f GitHub b message "style.css added" w "3 minutes ago". 

**<mark>`git add .`</mark> vs** **<mark>`git add *`</mark> :** `.` = kol 7aga f el folder (7atta el files elly btebda2 b no2ta zay <mark>`.gitignore`</mark> ). <mark>`*`</mark> = el shell beyfokkaha le asami el files, fa momken yensa el files el makhfeya. El a7san: <mark>`git add .`</mark> 

###### **Fork (slides 31-33)** 

**Fork** : nos5a men repo 7ad tany **f GitHub account bta3ak** . Bet5allik te3addel aw tekabbar el project <u>men gheir ma tela2 el project el asly. Ghaliban bteb2a no2tet bedaya le project gedeed. El project el</u> asly esmo **upstream** . 



<!-- Start of picture text -->
1 fork (GUI)<br>Upstream (el asl) 4 pull request Origin (el fork bta3ak)<br>5 merge (el PR) 2 clone 3 pull / push<br>Upstream maintainer Fork developer (enta)<br><!-- End of picture text -->

###### **~~Slide 31~~** 

E2ra rasmet el fork bel tarteeb. 

###### **<u>Solution</u>** 

1. **fork** : men GitHub (zorar **Fork** fo2 3al yemeen, slide 33 3ala repo freeCodeCamp → "Create a new fork"). Ba2a 3andak nos5a online = **origin** bta3ak. 

2. **clone** : tensa5 el origin bta3ak 3ala gehazak <mark>(</mark> <mark>`git clone URL-bta3-el-fork` )</mark> . 

3. **pull / push** : teshta3'al 3adi: branch, add, commit, w <mark>`git push`</mark> le **origin** (3andak permission 3aleih la2eno bta3ak). 

4. **pull request** : men el fork bta3ak le el **upstream** : "ana 3amalt 7aga kwayesa, dmojha 3andoko". 

5. **merge (the PR)** : el **upstream maintainer** howa elly bey-review w y-merge. Enta mesh te2dar te-push 3al upstream mobashratan. 

**Eng. Mahmoud Hassan** 

**01154161567** 

**11** 

**"Good practice to fork in your online GitHub account first"** w **"fork only through the GUI"** : el fork mesh command f Git, da feature f GitHub (el website), fa bet3melo men el browser. Ba3d keda kol 7aga zay el clone bezabt (slide 32: "the forked copy now becomes the origin"). 

###### **<u>Clone vs Fork (so2al exam mashhoor)</u>** 

||**Clone**|**Fork**|
|---|---|---|
|**El nos5a fen**|3ala**gehazak**(local).|3ala**GitHub**f account-ak (online).|
|**Bet3melo b**|Git command:<br>`git clone`.|zorar Fork f GitHub (GUI).|
|**Emta**|enta f el team w 3andak<br>permission te-push.|mesh f el team (open source) aw 3ayez tebda2 project<br>gedeed men project mawgood.|
|**El ta3deel beyrou7**<br>**fen**|push mobashratan le el repo<br>(origin).|push le fork-ak, ba3dein**PR**le el upstream.|



W 3amaleyan beyesta5demo m3 ba3d: **fork** (online) → **clone** el fork (local). 

###### **Remote repositories (slide 35)** 

**Remote repository** : repo mawgood f makan tany: 3al internet, 3al network, aw 7atta folder tany 3ala nafs gehazak. Te2dar yekoon 3andak **aktar men remote** , kol wa7ed ya read-only ya read/write bel nesba-lak. 

|**Command**|**Ettegah**|**Bey3mel eh**|
|---|---|---|
|`git push`|local→remote|yeb3at commits-ak lel remote.|
|`git fetch`|remote→local|ygeeb el gedeed men el remote le el local repo,**mesh bey-merge**f el<br>branch elly enta 3aleih. Te2dar te-merge manually lw 3ayez.|
|`git pull`|remote→local|ygeeb el gedeed**w y-merge-o**f el branch bta3ak. Ya3ni**pull = fetch +**<br>**merge**.|





<!-- Start of picture text -->
GitHub A B C<br>(7ad tany 3amal push le C)<br>Ba3d git fetch Ba3d git pull<br>Gehazak<br>A B C A B C<br>master origin/master master = origin/master<br>el files bta3tak lessa 3and B fetch + merge: el files et3addelet<br><!-- End of picture text -->

Garrabtaha fe3lan: 7ad 3amal push le commit gedeed (C). Ba3d <mark>`git fetch` :</mark> 

**Eng. Mahmoud Hassan** 

**01154161567** 

**12** 

```
$ git fetch
From github.com:team/helloworld
   15007a2..587c485  master     -> origin/master
$ git status
On branch master
Your branch is behind 'origin/master' by 1 commit, and can be fast-forwarded.
  (use "git pull" to update your local branch)
$ git pull
Updating 15007a2..587c485
Fast-forward
 f | 1 +
```

<mark>`origin/master`</mark> = "Git fakker master 3ala GitHub fen". Fetch bey7addes da bas. El master bta3ak (w el <mark>`git log`</mark> files) mesh beyet7arrak 3'eir b merge/pull. **Fetch ameen** : te2dar tbos 3al gedeed <mark>(</mark> <mark>`origin/master` ,</mark> <mark>`git diff` )</mark> abl ma tedmoj. 

###### **<u>Origin vs Upstream</u>** 

|**origin**|**upstream**|
|---|---|
|el repo elly enta 3amalt menno clone. F 7alet el fork:<br>**el fork bta3ak**(nos5etak).|el**repo el asly**elly enta 3amalt menno fork.|
|Git bey-add-o lewa7do ma3<br>`git clone`.|enta bet-add-o b edak:<br>`git remote add upstream`<br>`URL`|



```
$ git remote add upstream https://github.com/freeCodeCamp/freeCodeCamp.git
$ git remote -v  # list el remotes
origin    https://github.com/YOU/freeCodeCamp.git (fetch)
origin    https://github.com/YOU/freeCodeCamp.git (push)
upstream  https://github.com/freeCodeCamp/freeCodeCamp.git (fetch)
upstream  https://github.com/freeCodeCamp/freeCodeCamp.git (push)
$ git fetch upstream  # hat el gedeed men el asl
$ git merge upstream/main  # 7addes nos5etak
$ git push origin main  # w 7addes el fork online
```

**Leh el 3 sotoor el a5eera?** el upstream beyet3'ayyar kol yom, w el fork bta3ak mesh beyet7addes <u>lewa7do. Fa bt-fetch men upstream w te-merge w te-push le origin 3ashan teb2a up to date.</u> 

###### **Install & configure git (slides 38-39)** 

**Install:** Windows: "Git for Windows" (bey-nazzel **Git Bash** w **Git CMD** ). MacOS: men git-scm.com aw <mark>`xcode-select --install` .</mark> Linux: ghaliban mawgood (aw <mark>`sudo apt install git` )</mark> . 

Aw **GitHub Desktop** : program GUI law mesh 3ayez terminal. 

- Efta7 el terminal w **configure** esmak w email-ak (marra wa7da bas 3ala el gehaz): 

```
$ git config --global user.email "you@example.com"
```

- **`$ git config --global user.name "Your Name" $ git config --list`** _`# tet2akked`_ `user.email=you@example.com user.name=Your Name` 

**Eng. Mahmoud Hassan** 

**01154161567** 

**13** 

## **So2al** <mark>1</mark> 

Leh lazem name w email abl awel commit? W eh ma3na <mark>`--global` ?</mark> 

###### **<u>Solution</u>** 

Kol commit beyetketeb 3aleih **meen 3amalo** (Author: name <email>). Da el **accountability** elly f slide 2. Law mesh 3amel config, Git mesh hay5allik te-commit w ye2ollak "Please tell me who you are". W a7san el email yeb2a nafs email GitHub 3ashan el commits tetrebet b profile-ak. <mark>`--global`</mark> = el setting le **kol el repos** 3ala el gehaz da (bet-et7att f file <mark>`~/.gitconfig`</mark> ). Men gheirha ( <mark>`git config user.name ...`</mark> gowa repo) bteb2a le el repo da bas. 

#### **CLI exercise (slides 45-47) metnaffez** <u>O</u> 

Nafazt el exercise bezabt b nafs el tarteeb f terminal 7a2ee2y (Git 2.43). Di el commands w el output el fe3ly: 

**Slide 45** <mark>1</mark> 

Configure, init, create a file, add, commit. 

###### **<u>Solution</u>** 

```
$ git config --global user.email you@example.com
```

```
$ git config --global user.name "Your Name"
$ git init  # 3amal repo gedeed fady f el folder (folder .git)
Initialized empty Git repository in /home/me/demo/.git/
$ touch newfile  # file fady gedeed
$ git status
On branch master
No commits yet
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        newfile
$ git add newfile
$ git status
Changes to be committed:
        new file:   newfile
$ git commit -m "added newfile"
[master (root-commit) 54dacc3] added newfile
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 newfile
```

**Untracked** = Git shayef el file bas mesh betsageloh. Ba3d <mark>`git add`</mark> ba2a **"Changes to be committed"** (f el staging). **root-commit** = awel commit f el repo. W zay el slide ma bet2ool: "That created a default branch called master" (el branch beyet3emel fe3lan m3 awel commit). _ 

# **~~Slide 46~~** ~~<mark>1</mark>~~ 

Create a branch, switch to it, check, status, log. 

**Eng. Mahmoud Hassan** 

**01154161567** 

**14** 

###### **<u>Solution</u>** 

- **`$ git branch my1stbranch`** _`# yesna3 el branch bas (enta lessa f master)`_ 

- **`$ git checkout my1stbranch`** _`# yena2alak 3aleih`_ `Switched to branch 'my1stbranch'` **`$ git branch`** _`# el * = enta fen`_ `master * my1stbranch` **`$ git status`** `On branch my1stbranch nothing to commit, working tree clean` **`$ git log`** `commit 54dacc30e5ea4ee5eafb7212531c3a141c2ce5a9 Author: Your Name <you@example.com> Date:   Mon Dec 14 08:39:51 2026 +0000` 

###### `added newfile` 

**Alternative** f satr wa7ed: <mark>`git checkout -b my1stbranch`</mark> (create + switch). F el versions el gedeeda kaman: <mark>`git switch my1stbranch`</mark> w <mark>`git switch -c my1stbranch`</mark> , nafs el fekra. 

<mark>`working tree clean`</mark> = mafeesh ta3deel mesh mtsagel. <mark>`git log`</mark> beyewarrik kol commit: el hash el kamel, meen, emta, w el message ( <mark>`git log --oneline`</mark> = satr le kol commit). 

###### **~~Slide 47~~** 

Revert, switch to master, merge, delete the branch. 

###### **<u>Solution</u>** 

- **`$ git revert HEAD --no-edit`** _`# commit gedeed bey3mel 3aks a5er commit`_ `[my1stbranch 5901618] Revert "added newfile"` 

- `1 file changed, 0 insertions(+), 0 deletions(-) delete mode 100644 newfile` **`$ git checkout master`** `Switched to branch 'master'` **`$ git merge my1stbranch`** `Updating 54dacc3..5901618 Fast-forward delete mode 100644 newfile` **`$ git log --oneline`** `5901618 (HEAD -> master) Revert "added newfile" 54dacc3 added newfile` 

- **`$ git branch -d my1stbranch`** `Deleted branch my1stbranch (was 5901618).` 



<!-- Start of picture text -->
1) ba3d git commit 2) branch + checkout 3) git revert HEAD 4) master + merge 5) git branch -d<br>A A A A' A A' A A'<br>master master master master master<br>my1stbranch my1stbranch my1stbranch<br>HEAD  →  master HEAD  →  my1stbranch A' = 3aks A (newfile et-mase7) fast-forward el label bas et-mase7<br><!-- End of picture text -->

**Eng. Mahmoud Hassan** 

**01154161567** 

**15** 

**git revert** mesh bey-mse7 commit men el history. Howa bey3mel **commit gedeed** bey3mel el 3aks (law el commit da dakhal satr, el revert yesheelo). Fa el history yefdal amen le el team (7ad momken yekoon 3amal pull lel commit el adeem). <mark>`--no-edit`</mark> = ma-teftahleesh editor a3'ayyar el message, esta5dem el default <mark>`Revert "..."`</mark> . 

**Fast-forward** = master mafeehoosh commits gedeeda ba3d ma el branch et3amal, fa Git bas za2a el label bta3 master le2odam le a5er commit f el branch (mafeesh merge commit). 

**Ekhd balak:** f el exercise mafeesh ay commit et3amal 3ala my1stbranch abl el revert. Fa <mark>`HEAD`</mark> kan **"added newfile"** nafso, w el revert mase7 newfle,i w el merge na2al el mas7 le master. F el a5er master mafeehoosh newfile! (Garrabtaha.) El exercise el "sa7" lel fekra: e3mel ta3deel 3al branch w commit <mark>(</mark> <mark>`echo hello > newfile` ,</mark> <mark>`git add .` ,</mark> <mark>`git commit -m "edit"` )</mark> **abl** el revert, fa el revert yel3'y el ta3deel bas. 

###### 

###### **git & VS Code (slides 51-55)** 

VS Code feeh Git **gowah** : kol zorar beyshaghal git command f el 5afa2. Nafs el commands elly fatet bas b zorayer: 



<!-- Start of picture text -->
Initialize + Stage Message Publish<br>Open Folder Repository Changes (U) (A) + Commit Branch<br><!-- End of picture text -->

1. **Slide 52:** Explorer → **Open Folder** . Ba3dein icon **Source Control** (el 3'osn) → **Initialize Repository** (= <mark>`git init`</mark> ). 

2. Ta7t **Changes** hatla2y el files b 7arf **U** . Dos **+** (= <mark>`git add`</mark> ) fa yen2elo **Staged Changes** b 7arf **A** . 

3. Ekteb message ("files added") → ✓ **Commit** (= <mark>`git commit -m`</mark> ). 

4. **Publish Branch** = ye3mel repo 3ala GitHub (public/private) w y-push (= <mark>`git remote add`</mark> + <mark>`git push` )</mark> . F el a5er (slide 55) el repo **MyFirstGitHub** zahar online. 

5. Ta7t 3al shemal f **status bar** : esm el branch el 7aly (main). Law gambo ***** ya3ni feeh ta3deelat mesh mtsagela. 

|**7arf**|**Ma3nah f Source Control**|**Bel command**|
|---|---|---|
|**U**|**Untracked**: file gedeed Git mesh betsagel-o.|ba3d touch / file gedeed|
|**A**|**Added**: file gedeed et7att f el staging.|ba3d git add|
|**M**|**Modified**: file mtsagel w et3addel.|edit le file adeem|
|**D**|**Deleted**: file mtsagel w etmasa7.|mas7 file|



###### **Branch + gutter colors** **<u>(slide 53)</u>** 

**Ctrl+Shift+P** → **Git: Create Branch...** → esmo "New Feature 2" (VS Code beyghayyar el masafa le "-" fa yeb2a <mark>`New-Feature-2` ,</mark> la2en esm el branch mayenfa3sh yeb2a feeh masafat). El status bar yeghayyar le <mark>`New-Feature-2`</mark> . W enta bet-edit, el **gutter** (el 3amood gamb ar2am el sotoor) beyewarrik eh elly et3'ayyar men a5er commit: 

**Eng. Mahmoud Hassan** 

**01154161567** 

**16** 



<!-- Start of picture text -->
1 <body><br>2   <div><br>3     hello world.... ←  blue: modified<br>4     new line added here ←  green: added<br>5   </div><br>(el satr kan hena w et-mase7) ←  red<br>6 </body><br><!-- End of picture text -->

**Green** = satr **added** (gedeed). 

- **Blue (shaded)** = satr **modified** (kan mawgood w et3addel). 

- **Red** (sahm sa3'ayar) = sotoor **deleted** kanet hena. 

###### **Merge men VS** **<u>Code (slides 54-55)</u>** 

Erga3 **main** (dos 3al branch f el status bar) → f Source Control dos **...** → **Branch** → **Merge Branch...** → e5tar <mark>`New-Feature-2`</mark> . W ba3dein Sync/Push. Slide 54 kaman bet-warry **Output → Git** : hatla2y kol el commands elly VS Code shaghalha ( <mark>`git status`</mark> , <mark>`git config`</mark> , <mark>`git for-each-ref` .</mark> ..). Ya3ni el GUI howa nafs el CLI bezabt. 

###### **Mola7zat 3ala el lecture** 

- **Slide 29:** "This moves the changed files into a staging area on the GitHub repository". La2: el staging area **3ala gehazak** (gowa <mark>`.git` )</mark> . Mafeesh 7aga betrou7 GitHub 3'eir b <mark>`git push`</mark> . 

- **Slide 7:** "a clone is a copy that is in sync with GitHub": el sync **mesh automatic** . Lazem <mark>`git pull`</mark> / <mark>`git push`</mark> b edak. 

- **Slide 13:** "your repository's **.git** , root, or docs directory": el sa7 **.github** (mesh .git). Folder <mark>`.git`</mark> da el history bta3 Git, GitHub mesh bey-display menno 7aga. 

- **Slide 47 (exercise):** mafeesh commit 3ala my1stbranch abl <mark>`git revert HEAD` ,</mark> fa el revert beyel3'y "added newfile" nafso w **newfile byetmese7** , w el merge beyna2al el mas7 le master (part 11, garrabtaha). 

- **Slides 29, 47:** PowerPoint 7awwel el shartateen le shorta tweela: " **–m** ", " **–no-edit** ". F el terminal lazem <mark>`-m`</mark> w <mark>`--no-edit`</mark> (2 hyphens 3adeya). Law 3amalt copy men el slide el command hayedrab. **Slide 45:** " **T** ouch" w " **G** it add" b capital: el commands **small letters** . W <mark>`touch`</mark> mesh mawgood f Windows CMD / Git CMD: esta5dem **Git Bash** aw e3mel el file men el Explorer. 

- **Slides 19, 45 vs screenshots:** el kalam bey2ool **master** w el screenshots kollaha **main** . GitHub men 2020 beysamy el default **main** ; Git 3ala gehazak 7asab el version/config <mark>(</mark> <mark>`init.defaultBranch` )</mark> . Nafs el fekra. 

- **Slide 31:** "fork only through the GUI": sa7 le Git, la2en el fork feature f GitHub mesh git command. (Feeh kaman GitHub CLI <mark>`gh repo fork`</mark> , bas mesh f el course.) 

- **Slide 39:** "Open the git CMD as administrator": mesh mo7tag administrator le git config aw commits. 

- **Typos:** slide 35 "remote **reps** " (repos), slide 46 "switched **form** " (from), slide 45 "create the branch and **making** ". W tar2eem el slides beyenot (8, 34, 36-37, 40-44, 48-50 mesh mawgooda): ghaliban slides hidden, mafeesh 7aga na2sa f el shar7. 

**Eng. Mahmoud Hassan** 

**01154161567** 

**17** 

**Cheat sheet f safha (slide 56: Summary)** 

El summary: **01** GitHub repo online (part 5-6) · **02** Clone, Fork, and Terminal (part 7-11) · **03** Git & VS Code (part 12). 

|**Command**|**Bey3mel eh**|
|---|---|
|`git config --global user.name "X"`|esmak (w<br>`user.email`el email) le kol el repos.|
|`git init`|repo gedeed f el folder el 7aly.|
|`git clone URL`|nos5a local men repo online (origin).|
|`git status`|eh elly et3'ayyar / f el staging / untracked + enta f anhy branch.|
|`git add file` /<br>`git add .`|working directory→staging.|
|`git commit -m "msg"`|staging→local repo (snapshot + message).|
|`git log`/<br>`git log --oneline`|history el commits.|
|`git branch`|list el branches (* = el 7aly).|
|`git branch name`|branch gedeed (men gheir switch).|
|`git checkout name`|switch le branch.|
|`git checkout -b name`|create + switch.|
|`git merge name`|dmoj branch "name" f el branch el 7aly.|
|`git branch -d name`|mas7 branch (ba3d el merge).|
|`git revert HEAD --no-edit`|commit gedeed bey3mel 3aks a5er commit.|
|`git push`|local→remote.|
|`git fetch`|remote→local repo, men gheir merge.|
|`git pull`|fetch + merge.|
|`git remote add upstream URL`|ydeef remote esmo upstream (el repo el asly).|
|`git remote -v`|list el remotes.|



###### **Tamreen** 

###### **Part A: MCQ** 

1. Git is: 

   - (a) a website (b) a distributed version control 

   - system (c) a programming language (d) a text editor 

2. GitHub is: 

   - (a) the same as Git (b) a hosted platform for Git repositories (c) a database engine (d) a git command 

3. In a distributed VCS: 

   - (a) only the server has the history (b) every developer has the full history (c) you can't commit offline (d) there are no branches 

4. Which command moves changes into the staging area? 

   - (a) git commit (b) git push (c) git add (d) git fetch 

5. <mark>`git fetch` :</mark> 

   - (a) downloads and merges (b) downloads without merging (c) uploads commits (d) deletes a branch 

6. <mark>`git pull`</mark> equals: 

   - (a) fetch + merge (b) add + commit (c) clone + push (d) commit + push 

**Eng. Mahmoud Hassan** 

**01154161567** 

**18** 

7. In a fork setup, **upstream** is: 12. A green bar in the VS Code gutter means a line (a) your fork (b) the original repo you forked from (c) was: your local repo (d) the staging area (a) deleted (b) modified (c) added (d) in conflict 

8. A copy of a repo on your own GitHub account: 13. <mark>`git revert HEAD --no-edit` :</mark> (a) clone (b) fork (c) branch (d) commit (a) erases the last commit from history (b) adds a 

9. Asking someone to review and approve your new commit that undoes the last commit without changes before they become final: opening an editor (c) switches to HEAD (d) edits (a) commit (b) push (c) pull request (d) fetch the last message 

10. <mark>`git checkout -b dev` :</mark> 14. <mark>`git config --global user.name "Ali"`</mark> sets the (a) deletes dev (b) creates dev and switches to it (c) name for: merges dev (d) lists branches (a) this repo only (b) all repos on this computer (c) the GitHub account (d) the remote 

11. After a branch is merged it should be: (a) forked (b) deleted (c) reverted (d) cloned 

###### **Part B: ekteb** **<u>el command</u>** 

15. Create a new local repository in the current folder. 19. Bring the new commits from GitHub without 16. Stage all changed files. changing your files. 17. Commit the staged files with the message "fix 20. Merge branch <mark>`feature-x`</mark> into <mark>`main`</mark> (2 commands). 

login". 

18. Download the project 21. Delete branch <mark>`feature-x`</mark> after merging. https://github.com/acme/shop.git to your computer. 22. Link your fork to the original repo under the name upstream. 

**rtt** **<u>C: scenarios: scenariosscenariosnariosariosriosos</u>** 

23. Put in order: <mark>`git push -u origin fix` ,</mark> <mark>`git add`</mark> 27. On <mark>`main`</mark> : <mark>`git checkout -b test` ,</mark> edit <mark>`a.txt` ,</mark> `.` , <mark>`git clone URL`</mark> , <mark>`git commit -m "fix"` ,</mark> <mark>`git git add .` ,</mark> <mark>`git commit -m "t"` ,</mark> <mark>`git checkout checkout -b fix`</mark> . <mark>`main`</mark> . Is the edit in <mark>`a.txt`</mark> visible now? Why? 

24. <mark>`git status`</mark> says: "Your branch is behind 28. Why is <mark>`git revert`</mark> safer than deleting a commit 'origin/main' by 2 commits, and can be faston a shared branch? forwarded." What happened, and what do you run? 29. Give 2 differences between clone and fork. 

25. Ali ran <mark>`git commit`</mark> but his change does not 30. What does <mark>`[main 7e89506] style.css added`</mark> appear on GitHub. Why? tell you? 

###### **Partt** **<u>C: scenarios: scenariosscenariosnariosariosriosos</u>** 

26. You want to add a feature to an open-source project where you have no write access. Write the steps. 

###### **Egabat** 

**A:** 1 (b)   2 (b)   3 (b)   4 (c)   5 (b)   6 (a)   7 (b)   8 (b)   9 (c)   10 (b)   11 (b)   12 (c)   13 (b)   14 (b) 

**15:** <mark>`git init`</mark> **16:** <mark>`git add .`</mark> **17:** <mark>`git commit -m "fix login"`</mark> **18:** <mark>`git clone https://github.com/acme/shop.git`</mark> **19:** <mark>`git fetch`</mark> **20:** <mark>`git checkout main`</mark> w ba3dein <mark>`git merge feature-x`</mark> **21:** <mark>`git branch -d feature-x`</mark> **22:** <mark>`git remote add upstream URL-el-asl`</mark> 

**23:** clone → checkout -b fix → add . → commit → push -u origin fix <mark>(</mark> <mark>`-u`</mark> awel marra 3ashan yerbot el branch bel remote). 

**Eng. Mahmoud Hassan** 

**01154161567** 

**19** 

**24:** 7ad tany 3amal push le 2 commits, w enta 3amalt fetch fa Git 3aref enak mt2a55ar b 2. Shaghal <mark>`git pull`</mark> (aw <mark>`git merge origin/main`</mark> ). "Fast-forward" = mafeesh 3andak commits gedeeda, fa mafeesh conflict. 

**25:** el commit **local** bas. Nasy <mark>`git push`</mark> . 

**26:** Fork men GitHub → <mark>`git clone`</mark> el fork → <mark>`git checkout -b feature`</mark> → add, commit → <mark>`git push`</mark> le origin (el fork) → efta7 **pull request** men el fork le el upstream → el maintainer y-review w y-merge. **27:** La2. El commit mawgood f branch <mark>`test`</mark> bas. Lama 3amalt checkout main, Git rag3a3 el files le shakl main. Mesh hayzhar 3'eir ba3d <mark>`git merge test`</mark> . 

**28:** revert bey3mel **commit gedeed** w mesh bey3'ayyar el history; lw mas7t commit w 7ad tany 3ando, el histories hatet5ane2 (el team kollo yetla5bat). 

**29:** clone = nos5a **local** 3ala gehazak b <mark>`git clone` ;</mark> fork = nos5a **online** f GitHub account-ak b zorar Fork. Clone lel team elly 3ando permission; fork lama mesh 3andak write access w bet-contribute b PR. 

**30:** el commit et3amal 3ala branch **main** , el id bta3o **7e89506** , w el message "style.css added". 

**Eng. Mahmoud Hassan** 

**01154161567** 

**20** 

