# Issue Rules

### Project
 * Collect issues into a single project and create a branch for this project
   * The project branch is created on **"Owner's Repository"**
 * Naming Rule of project name:
   * [project code]: [free naming]
   * Exmaple: "pe: Production Environment"
 * Naming Rule of project code:
   * Two alphabet (no number allow, all lower case)

### Milestone
 * Category of issues
   * **Backlog**: New function/request will do in the future
   * **Bug**: Bug for exist functions

### Label
 * Status of issues
   * **not coding**: There is not an issue about coding
   * **invalid**: Information is not clear or bug can't reproduce
   * **wontfix**: Not a bug or don't create new function, close the issue.

# Working Process
### Before start working
 * Install Git in your local PC
 * Make sure your GitHub ID have authority to read and write repository (esutek/actinbox)
 * Fork esutek/actinbox repository to your own account on GitHub
 * Clone [your account]/actinbox to you local PC
 * Keep your [your account]/actinbox synced with esutek/actinbox
   * Reference to [this document of GitHub Help](https://help.github.com/articles/syncing-a-fork/)
     * But, don't name new remote repository as "upstream", please name it as "esutek"

### Working branch
 * You should create **new branch of the repository in your account** for a issue as your **working branch**. 
  * The Naming rule of working branch: [prefix]+[issue number]. 
    * For different branch, the prefix are as following:
      * trim: prefix = t
      * grow-[project_code] = [project_code]
    * Please refer [[IssueRules]] to get more information about branch
  * Example:
````bash
git checkout -b da3325 grow-da
git checkout -b t1352 trim
````

### Process of fixing an issue
1. Write [[UnitTesting]]/[[Testing Scripts of Actinbox]] scripts for this issue
1. Create Pull Request for these testing scripts
  * Reference [[ReleaseProcess]] to decide which branch should merge into 
1. Assign a developer as viewer of this Pull Request (testing scripts)
1. Developer merge this Pull Request (testing scripts)
1. Coding for these testing scripts
1. Create Pull Request for these coding
1. Assign viewer of this Pull Request (coding)
1. Viewer view changes of code
1. Viewer merge this Pull Request (coding) into esutek/actinbox:dev
 * If viewer find conflict, ask coder to fix that, untill viewer will be able to auto merge Pull Request
1. Viewer close this issue
1. The developer is free to delete the working branch after merging


### Process of Pull Request in esutek/actinbox
1. Fetch and merge esutek/actinbox:(dev/fix) to your working branch in local repository.
 * Do this step usually, keep your working branch up-to-date with esutek/actinbox.
 * Do this step after you fix issue and before you create pull request.
 * Fix conflict & commit, if there are any conflict happened when you merge esutek/actinbox.
 * Push to the repository of your account.
1. Create working branch which naming by issue number on local repository and make sure it has switched to working branch.
1. Push working branch to the repository of your account.
1. Create pull request to esutek/actinbox repository
  * From [your account]/actinbox:[working branch] to esutek/actinbox:(dev/fix)
  * Assign one of the members as a viewer to view the code of this pull request
  * You can only create pull request after your fist commit & push 
1. Coding, Commit to working branch on local repository
1. Push your working branch & commit on local repository to [your account]/actinbox
  * Push at least once a day