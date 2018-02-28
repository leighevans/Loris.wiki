# Contributing to LORIS
If you would like to contribute to the LORIS codebase, please consult our instructions on [Contributing to the Code](#contributing), our [Contributing Guidelines](#guidelines), and our [Code Review Checklist](#codereviewchecklist). Then, you may fork our repository and send us a pull request.

Code is merged after having been reviewed using our Code Review Checklist and tagged with [PassedCodeReview](https://github.com/aces/Loris/pulls?q=is%3Aopen+is%3Apr+label%3APassedCodeReview) and [PassedManualTests](https://github.com/aces/Loris/labels/PassedManualTests). 
The new [Pull Request template (available after 17.0 release)](https://github.com/aces/Loris/blob/master/PULL_REQUEST_TEMPLATE.md) has guidelines for how to submit a contribution. 

_If there are any issues with your pull request, please address them and assign it back to the original reviewer._

***
1. [Contributing to the Code](#contributing)
2. [Contributing Guidelines](#guidelines)
3. [Code Review Checklist](#codereviewchecklist)
4. [Code Review Project](#codereviewproject)

# <a name="contributing"></a>1. Contributing to the Code

* [Making a Pull Request](#pullrequest)
* [Choosing Branch and _[branch] label_](#choosingbranch)
* [Understanding Labels](#understandinglabels)

## <a name="pullrequest"></a>Making a Pull Request

### Preamble

As part of the **open source** community on _**GitHub**_, **_LORIS_** welcomes any contribution to the code issued by collaborators or any other member of the open source community. The following document is meant to aid in **understanding the process** of issuing pull requests to the **_LORIS_** codebase. Following the guidelines below helps streamline the review process and allows for safer and faster release cycles. 

### Definitions

_**GitHub**_ offers several systems for organising _Pull Requests_ and _Issues_. **_LORIS_** uses these systems as defined below.

 - **_Reviewers:_** Members selected for code review of the Pull Request in question.
 - **_Assignees:_** Members selected for manual testing of the Pull Request in question.
 - **_Milestones:_** Target release version for the PR.
 - **_Labels:_** Set of descriptors facilitating processing of a PR.
 - **_Projects:_** Tool grouping Pull Requests by there stage in the code review project. See Code Review rules for more details.
 - **_Base Branches:_** Descriptors of the nature of the pull request. _Bugfix_, _minor_ or _major_.

### Procedure

_In order for a Pull Request to be processed as quickly as possible, it is crucial for each party involved to fulfill their responsibilities as follows._
> Note that only developers who are members of our GitHub _loristeam_ can add labels and milestones to PRs. 

The tasks below lie with the _**Developer issuing the Pull Request**_:
   1. Choosing the **correct branch** to issue the Pull Request. See [_Choosing Branch and [branch] label_](https://github.com/ridz1208/Loris/wiki/Contributing-to-the-Code#choosing-branch-and-branch-label) section below
   1. Provide a **clear description** for the Pull Request. Following the suggested template is generally the best option.
   1. Adding any necessary **related PRs, tickets or context** documents.
   1. Selecting the **[branch] label** that matches the branch and thus reflects the type of code changes.
   1. Selecting **appropriate labels**. [Labels](Contributing-to-the-Code#understanding-labels-developer-and-repository-manager) are explained in detail below.
   1. When possible **selecting a reviewer**. The best reviewers are the module experts (often suggested automatically on GitHub).

The tasks below lie with the _**Senior Developers and Repository Managers**_:
   1. Confirm choice of **Branch**, **Reviewers** and **Labels**.
   1. Make **suggestions for testers** through comments. Different sections of codes can have different independent testers.
   1. Assign the Pull Request to a **Milestone** to reflect which **LORIS release** it will be in.

## <a name="choosingbranch"></a>Choosing Branch and _[branch] label_

_Branch and label selection will depend on the type of changes in the code:_

 - **Bug Fixes**
   - Branch: `bugfix`
   - Label: _[branch] bugfix_
   - Content: Generally these changes do not require SQL scripts and are concise with the sole objective to correct on single problem in the code.

 - **Minor Changes** and **Small Features**
   - Branch: `minor`
   - Label: _[branch] minor_
   - Content: Features affecting self-contained components such as modules. Additions to Libraries, API or modules that do not change and function signatures. 

 - **Major Changes**, **Non Backwards-Compatible Changes** and **Large Features**
   - Branch: `major`
   - Label: _[branch] major_
   - Content: Any change modifying a function signature in a library class. Features require extensive LORIS-wide testing. New complex systems and features spanning across multiple modules and libraries. Deprecated functions clean-up.

### Special cases
 
 - When a Pull Request contains **multiple types** of changes, it is suggested to divid the PR into multiple smaller ones when possible and issuing them separately; smaller pull requests are easier to review and tend to contain less of a risk of damage to the remainder of the code.

 - In the event that a Pull Request can not be subdivided into smaller ones, it should be categorized in respect to the **most impacting change** it contains (i.e. a PR containing both bug fixes and minor features would be considered as a minor feature request and would then be issued to the minor branch).

### Considerations

 - **Label-branch Hack:**
   - GitHub page: _Pull Requests_
   - Problem: GitHub does not allow searching or filtering by base branch selected for a PR.
   - Temporary Solution: 3 additional labels created `[branch] bugfix`, `[branch] minor` and `[branch] major` use solely to reflect which branch the Pull Request is going to. Exactly one of these labels should be added on each PR.
   - Conditions for removal: GitHub adding filtering capabilities on repository branches.

 - **Milestone-Project Hack:**
   - GitHub page: _Project View_
   - Problem: GitHub does not allow searching or filtering cards by Milestone.
   - Temporary Solution: Create one _Code Review_ project per anticipated release.
   - Conditions for removal: GitHub adding filtering capabilities for cards by Milestone.

## <a name="understandinglabels"></a>Understanding Labels (_Developer_ and _Repository manager_)

_The following GitHub Labels are designed to be **mutually-exclusive**. The choice of Label should directly reflect the **base branch** the Pull request has been issued to. This label should be modified if base branch is changed under any circumstance._

![](https://via.placeholder.com/15/cc9966/000000?text=+) **[branch] bugfix**

![](https://via.placeholder.com/15/996633/000000?text=+) **[branch] minor**

![](https://via.placeholder.com/15/4d3319/000000?text=+) **[branch] major**

_The following GitHub Labels are designed to be **non mutually-exclusive**. Proper usage of these options facilitates triage, categorization and processing of a PR. Every flag added should have an **associated section in the main description** of the Pull Request justifying the requirement for the aforementioned flag; failure to so can delay the processing of the PR._

![](https://via.placeholder.com/15/66ff66/000000?text=+) **Add to Release Notes**
  - _Description_: PR change should be highlighted in Release notes, such as a key security fix, a new dependency, a new practice enforced by the codebase, or other significant change.  Not always but sometimes overlaps _Feature_ or _Caveat..._ tag.  ([Examples](https://github.com/aces/Loris/pulls?utf8=%E2%9C%93&q=is%3Apr%20-label%3AFeature%20label%3A%22Add%20to%20Release%20Notes%22%20-label%3A%22Caveat%20for%20Existing%20Projects%22%20))

![](https://via.placeholder.com/15/800080/000000?text=+) **API**
  - _Description_: PR introduces Modifications to the API code.

![](https://via.placeholder.com/15/000000/000000?text=+) **Blocked**
  - _Description 1_: PR awaiting the merge, resolution or rejection of an other Pull Request.
  - _Description 2_: PR flagged for potential rejection.

![](https://via.placeholder.com/15/f7c6c7/000000?text=+) **Bug Fix**
  - _Description_: PR contains bug fixes (not mutually exclusive with the `Feature` label).

![](https://via.placeholder.com/15/d4c5f9/000000?text=+) **Caveat for Existing Projects**
  - _Description_: PR contains changes that might impact the code or accepted practices of current active projects. Any non backwards-compatible change should have this flag. Any change to library function signatures should have this flag. 

![](https://via.placeholder.com/15/006b75/000000?text=+) **Cleanup**
  - _Description_: PR consists of at least one clean-up operation (could be backwards-compatible or not).

![](https://via.placeholder.com/15/d93f0b/000000?text=+) **Critical to release**
  - _Description_: PR is key for the release to which it has been assigned.

![](https://via.placeholder.com/15/ff99cc/000000?text=+) **Discussion Required**
  - _Description_: PR awaiting the resolution of a discussion between all involved parties. Discussion should occur on the conversation page of the PR. If discussion is done offline, a short summary is expected to appear on the conversation page.

![](https://via.placeholder.com/15/F0FFFF/000000?text=+) **Document for Release**
  - _Description_: PR adds or changes a feature such that the wiki (or other documentation) must be updated.  e.g. new module needs a wiki page, change to install process, imaging pipeline execution changes.  

![](https://via.placeholder.com/15/ffffcc/000000?text=+) **Documentation**
  - _Description_: PR contains modifications to the code documentation including test plans and wikis.

![](https://via.placeholder.com/15/1d76db/000000?text=+) **Feature**
  - _Description_: PR implements at least one new feature (not mutually exclusive with the `Bug Fix` label)

![](https://via.placeholder.com/15/66ccff/000000?text=+) **"Help! I don't understand Travis!"**
  - _Description_: TRAVIS disagrees with PR for mysterious reasons.

![](https://via.placeholder.com/15/DDDDDD/000000?text=+) **Meta**
  - _Description_: PR does something that organizes, upgrades, or manages the functionality of the codebase. ([Examples](https://github.com/aces/Loris/pulls?utf8=%E2%9C%93&q=is%3Apr%20label%3AMeta%20))

![](https://via.placeholder.com/15/ff5050/000000?text=+) **Needs Rebase**
  - _Description 1_: PR issued to the correct branch but contains conflicts with the current state of the target branch. 
  - _Description 2_: PR issued to the wrong branch. 

![](https://via.placeholder.com/15/eb6420/000000?text=+) **Needs Work**
  - _Description_: PR awaiting additional changes by the author or contains issues that the author needs to fix.

![](https://via.placeholder.com/15/09570E/000000?text=+) **Passed Manual Tests**
  - _Description_: PR has undergone proper testing by at least one peer.

![](https://via.placeholder.com/15/bfe5bf/000000?text=+) **SQL**
  - _Description_: PR contains SQL modifications such as schema changes and new SQL scripts.

![](https://via.placeholder.com/15/5319e7/000000?text=+) **Testing**
  - _Description_: PR contains test plan or automated test code (or config files for Travis)

![](https://via.placeholder.com/15/064785/000000?text=+) **UI**
  - _Description_: PR alters or improves the current User Interface.

# <a name="guidelines"></a>2. Contributing Guidelines

We'd love to have you contribute to Loris. The first thing you should do
before contributing is probably sign up for the [LORIS developers' mailing list](http://www.bic.mni.mcgill.ca/mailman/listinfo/loris-dev).

* [Development Branches](#developmentbranches)
* [Code Contributions](#codecontributions)
* [Ways to Get Started](#gettingstarted)

## <a name="developmentbranches"></a>Development branches

Pull requests should be based on and sent to the VERSIONNUMBER-dev branch of the version that you are targeting. The master branch is reserved for stable releases.

Your current version number can be found in the VERSION file under the LORIS root.

## <a name="codecontributions"></a>Code Contributions

If you'd like to contribute code, here are some things to keep in mind.

* If your changes require any table modifications, don't forget to modify the
  SQL/0000*.sql file(s) with your changes for new installs, and also
  include a patch for existing projects to apply to get your changes of which
  should be placed in the corresponding SQL/VERSIONNUMBER/ directory.
* Include a test for any new module in the modules/MODULENAME/test/
  directory. You can look at other modules for examples of how to write tests.
  If you have questions, feel free to mail the mailing list.
* Add your new tests to get auto-run by Travis in the .travis.yml to make sure that
  other people don't accidentally break your module.
* Check out our Coding Standards in the [docs/ directory](https://github.com/aces/Loris/tree/master/docs) and also our [Code Review Checklist](https://github.com/aces/Loris/wiki/Code-Review-Checklist) in the [GitHub Wiki](https://github.com/aces/Loris/wiki) and the Pull Request guidelines Readme in this directory. 
* Try and make sure you run PHP codesniffer using the standards file in
  docs/LorisCS.xml before sending any pull request, otherwise the Loris tests may
  fail and we won't be able to merge your pull request.
* Keep in mind that people are currently using Loris so try and make any changes
  backwards-compatible with existing installations. If you must change something
  in a non-backwards-compatible way, document it in your pull request description and
  tag it with "Caveat For Existing Projects" so that we know that the change needs
  to be mentioned in release notes. Non-backwards-compatible changes should be sent
  to the next major release (e.g. 17.X -> 18.0) while backwards-compatible changes should
  be sent to the next minor release (e.g. 17.1.0 -> 17.2.0) and backwards-compatible bug
  fixes should be sent to the next minor release update (e.g. 17.1.0 -> 17.1.1)

## <a name="gettingstarted"></a>Ways To Get Started

If you're looking for ideas for a way to contribute but don't know where to get
started, some ideas to get you started:

* You can browse some of our public [Issues](https://github.com/aces/Loris/issues)
* You can run PHP CodeSniffer on modules that haven't had it run yet.
* You can help improve our documentation if you find any parts of it confusing or
  lacking
* You can try and track down any bugs

# <a name="codereviewchecklist"></a>3. Code Review Checklist

Code is merged after having been reviewed using our Code Review Checklist below and tagged with [PassedCodeReview](https://github.com/aces/Loris/pulls?q=is%3Aopen+is%3Apr+label%3APassedCodeReview) and [PassedManualTests](https://github.com/aces/Loris/labels/PassedManualTests). 
The new [Pull Request template (available after 17.0 release)](https://github.com/aces/Loris/blob/master/PULL_REQUEST_TEMPLATE.md) has guidelines for how to submit a contribution. 

If there are any issues with your pull request, please address them and assign it back to the original reviewer. Please make sure any pull request you send addresses the following issues.

## Checklist

- [ ] 1.  Does it pass Travis CI? (Green checkmark)
- [ ] 2.  Do database calls use prepared statements?
- [ ] 3.  Does PHPCS appear to have been run? (If a new file, was it run through phpcs and added to travis.yml to ensure no regressions?)
- [ ] 4.  Are there automated tests for new code/modules? (And added to travis.yml so that they're autorun.)
- [ ] 5.  Is there any CSS/Javascript/PHP/HTML intertwined or are they all separated?
- [ ] 6.  Are there any schema patches? If so, is both the default schema modified and a patch for existing projects provided?
- [ ] 7.  Are the comments reasonable/understandable?
- [ ] 8.  Are the variable names meaningful? In the proper scope?
- [ ] 9.  Does the logic/structure make sense?
- [ ] 10. Are inheritance/classes/etc used appropriately, or is everything thrown into one class when it should be separated (don't be NDB_BVL_Instrument)?
- [ ] 11. Is there any copy/pasted code or are things in functions where possible?
- [ ] 12. Are functions short (ideally within one page unless there's a good reason not to be?)
- [ ] 13. Are the commit messages meaningful, atomic, and rebased/squashed into a clean tree?
- [ ] 14. Is the pull request appropriately named (starting with Module name or Core) and appropriately tagged? (Milestone, tags...)
- [ ] 15. Is the comment on the pull request meaningful and does it have all the information someone external would need to understand it? 
- [ ] 16. Are there any other implications for existing projects that need to be documented or addressed? (E.g. tags in config.xml. Pull request comments should reflect instructions to go into Release notes.)
- [ ] 17. Is there any potential impact on critical scripts in the tools/ directory?
- [ ] 18. Are things done in a backwards compatible manner where possible?

# <a name="codereviewproject"></a>4. Code Review Project

### Code-Review Project Usage

The content below serves as preliminary guidelines for using the ***Code Review*** project on the GitHub repository of LORIS. Failure or refusal to follow these guidelines shall be regarded as cause for disciplinary actions. 

* [Definitions](#definitions)
* [Procedure and General Workflow](#workflow)
* [Acknowledged Ambiguities](#ambiguities)


### <a name="definitions"></a>Definitions

 - **Needs Review:** This category serves as the main entry point of a PR into the CR Project. A PR under this category can be in one of the following states
   - PR has just been created and just entered the *Code Review Process*.
   - PR was previously in the *Author Needs To Incorporate Changes* category following a code change request and all changes requested have been made.
 - **Needs Testing:** This category generally holds PRs that have underwent the review process and should now be manually tested by a developer. A PR in this category that has not been reviewed can still undergo review. A PR under this category can be in one of the following states
   - PR has just been Reviewed and is continuing the *Code Review Process*.
   - PR was previously in the *Author Needs To Incorporate Changes* category following a manual test failure and all changes requested have been made.
 - **Discussion needs resolution:** This category contains PRs which need discussion before any party can take any action towards the code.
 - **Author Needs To Incorporate Changes:** This category all PRs that awaiting changes by their author. PRs under this section will not be considered by the review or testing team until they are moved in the appropriate category.
 - **Needs Senior Developer Review:** This category serves as the last step of the *Code Review process*, any PR under this category is considered ready for merging unless a senior developer expresses any concerns. A PR in this category can be transferred by the senior staff to any of the previously mentioned categories and a comment describing issues with the PR will be added accordingly.

***N.B.** In this section it is critical to define the difference between two similar terms.*
 - ***Code Review Process*** designates the entire life cycle of a Pull Request from creation to merging/closing
 - ***Code Review*** or simply ***Review*** designates the action of commenting, approving or requesting changes on a PR solely based on reading the code changes involved. The *Code Review* is a subset of The *Code Review Process*.

### <a name="workflow"></a>Procedure and General Workflow

***N.B.** Three distinct entities will be mentioned below. It is the responsibility of the reader to be sure to understand the difference between them.*
 - *Author*: Creator of the Pull Request. 
 - *Reviewer*: Developer responsible of asserting that the code changes of a particular Pull Request agree with the LORIS standards.
 - *Tester*: Developer responsible for manually testing the Pull request and asserting that changes made serve their purpose and do not cause any negative or unpredictable effects on the remainder of the codebase.

***N.B.** It is the responsibility of the author, reviewers and testers to place a Pull Request in the appropriate category.*
 
***N.B.** This process is not linear, depending on the circumstances a PR can go through several loops or multiple iterations of the same loop before being merged.*

 - A Pull Request is issued by its author to the LORIS GitHub repository on the appropriate branch. 
 - The author adds the *Code Review* project from the *Conversation* page of the PR
 - The author adds the newly created PR to the **Needs Review** category from the GitHub *Projects* page.
 - Reviewers select a PR from the available list in the **Needs Review** category and self-assign themselves as *Reviewer* if not done so already.
   - A reviewer can select a PR from the **Needs Testing** section if and only if the PR has not been approved already.
 - After the review is completed, reviewers have the mandate to transfer the PR into the appropriate category: 
   - **Needs Testing** if code changes were approved and the *Passed Manual Tests* label does not exist on the Pull Request. 
   - **Author Needs To Incorporate Changes** if code changes are requested by reviewer.
   - **Needs Senior Developer Review** if code changes are approved and the *Passed Manual Tests* label has already been added to the PR.
 - Testers select a PR from either the **Needs Testing** or **Needs Review** sections and self-assign themselves as *Assignee* if not done so already.
 - After the testing is complete, testers have the mandate to append the *Passed Manual Tests* Label to the PR. Otherwise, testers need to move the PR in the **Author Needs To Incorporate Changes** section and describe the error or failure.
 - Authors are responsible of managing their own PRs categorised as **Author Needs To Incorporate Changes** and subsequently transfer them into the appropriate category:
   - **Needs Review** if review has not yet been done on PR.
   - **Needs Testing** if review was successfully completed and PR is still missing manual testing.
   - **Discussion needs resolution** if extensive discussion is required and issue can not move forward before a conclusion is reached.
 - The above steps are repeated until PR is safe to be moved into the **Needs Senior Developer Review** category at which point the senior staff has the responsibility of either demoting the PR into one of the previous categories or merging the PR which terminates the *Code Review Process*.
 
### <a name="ambiguities"></a>Acknowledged Ambiguities
 - **Label:"Needs Work"** and **Category:"Author Needs To Incorporate Changes"** are completely redundant and will be so only as long as the CR Project is in testing phase. Make sure to update both variables when need be during this period.
 - **Label:"Discussion Required"** and **Category:"Discussion needs resolution"** are completely redundant and will be so only as long as the CR Project is in testing phase. Make sure to update both variables when need be during this period.
 - **Category:"Needs Review"** and **Category:"Needs Testing"** are not practically mutually exclusive. A PR can be tested while it is in **Needs Review** and can be reviewed while it is categorised as **Needs Testing**. Github *Labels* and *Review Status* should be used to determine the stage of the process at which a specific Pull request is currently. 

https://docs.google.com/drawings/d/1S6mK6_7G097_MT4mKX_NAXSdACZ_21ybAInyBizBjf8/edit?usp=sharing 