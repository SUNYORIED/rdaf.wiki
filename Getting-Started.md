
## Using the Explorer Tool
* Click an RDaF Stage to expand and see the RDaF Topics associated with that stage.
    * Hover your mouse over the Stage to see the description of that stage from the RDaF
* Click an RDaF Topic to see the Outcomes SUNY has defined as extensions of that Topic's Subtopics
    * Hover your mouse over the Outcomes button to see the RDaF Topic description
* Score an individual Outcomes as either Not Started or In Progress will expand the model to show proposed Activities and related elements. 
    * Hover your mouse over the RDaF Subtopic on an Outcome or Activity to see the details of the RDaF subtopic that Outcome or Activity extends.
* Click on the "Considerations" button for an Outcome or an Activity to expand a list of RDaF subtopics which SUNY classified as considerations for the topic (as opposed to Activities or Outcomes).
* Click on the "Activities" button to expand the Activities SUNY identified as being necessary to produce the Outcome. Each Activity may have Methods, Roles, Participants, Resources, Outputs or Considerations which can be expanded.
* Use the "Download Scores" button to download a CSV file of Outcome scores
* Use the "Reset Scores" button to reset all of the scores on all Outcomes
* See the [Prototype Data Model](https://github.com/SUNYORIED/rdaf/wiki/Prototype-Data-Model) for further details on SUNY's interpretation of the RDaF.  
* See the [User Stories](https://github.com/SUNYORIED/rdaf/wiki/User-Stories) for further details on the motivation behind this tool.

> [!TIP]
> If you're interested in deploying your own version of this tool, the instructions below provide a quick guide on how to do so via built-in GitHub functionality for hosting the tool, as well as some guidance on how to edit the underlying JSON-LD file that contains the mappings between the RDaF and the extensions.  

## Creating Your Own Version

If you want to implement your own version of the data model, or suggest changes to SUNY's mapping of the RDaF, the simplest way to do this is to:

1. make a fork of the repository
2. publish the tool as a webpage using the GitHub Pages feature 
3. edit the mappings in the graph.jsonld file
4. test your changes
5. submit a pull request to the SUNY repository to share your changes back (optional)

Instructions for each of these steps are provided below.

### **<u>Fork the Repository** :</u>
1. On GitHub.com, navigate to this repository (https://github.com/SUNYORIED/rdaf).
2. In the top-right corner of the page, click **Fork**.
   ![fork-button (1)](https://github.com/SUNYORIED/rdaf/assets/127824222/bcf0c139-e379-41f0-a7b3-3f7268fd82e7)<br />
3. Under "Owner," select the dropdown menu and click an owner for the forked repository. (This will normally be your GitHub user account name)
4. By default, the fork will be named 'rdaf', the same as this repository. You can change this if you want by supplying your own name, in the "Repository name" field. 
5. Click **Create fork**
6. A copy of the repository will now be available in your GitHub account.
   
### **<u>Publishing your own webpage from your repository :</u>**
1. On GitHub.com, navigate to your fork of the repository. 
2. Under your repository name, click **Settings**. If you cannot see the "Settings" tab, select the  dropdown menu, then click Settings.
   ![repo-actions-settings](https://github.com/SUNYORIED/rdaf/assets/127824222/b93e9b0c-b1e7-4f6c-8c5a-55faf870fe0d)
3. In the "Code and automation" section of the sidebar, click **Pages.**
4. Under "Build and deployment", under "Source", select **Deploy from a branch.**
5. Under "Build and deployment", use the branch dropdown menu and select a publishing source.  Choose "main" to deploy from the main branch.
   ![image](https://github.com/SUNYORIED/rdaf/assets/127824222/c6ad15a9-a59c-4906-95ee-e07b0d017035)
7. Use the root directory.
   ![image](https://github.com/SUNYORIED/rdaf/assets/127824222/215887b4-47aa-4b35-80c2-c283cbbb0bdc)
8. Click **Save**.
9. After a few minutes, the page should be available at https://<yourgithubaccountname>.github.io/<yourreopsitoryname>.  (For example, if your github account name is 'octocat' and you kept the default repository name of 'rdaf' when you forked it, the tool should load at https://octocat.github.io/rdaf)
10. Any changes you make in the main branch of your repository will be automatically published to this page.

## Modifying the RDaF Mappings File

The [graph.jsonld](https://github.com/SUNYORIED/rdaf/blob/main/data/json-ld/graph.jsonld) file contains all of data that is displayed in the tool. This file must parse as a valid JSON-LD file in order for the tool to work properly.  For a full guide to working with JSON-LD data, please refer to [JSON-LD Guide](https://json-ld.org/). This site also contains tools you can use to validate that a JSON-LD file is valid.  The instructions below provide guidance on how to use GitHub to edit the graph.jsonld file but a full explanation of the syntax of JSON-LD is out of scope for this guide.

See also the [Prototype Data Model](https://github.com/SUNYORIED/rdaf/wiki/Prototype-Data-Model) for further details on the schema used. 

* ### **<u>Edit the JSON-LD graph and commit the changes to your own repository.**

1. In your own fork of the repository, browse to the **graph.jsonld** file. Path: (rdaf/data/jsonld/graph.jsonld).
 ![image](https://github.com/SUNYORIED/rdaf/assets/127824222/6e3f1ef5-f825-4cbc-ab09-301f7014a7d3)<br>
3. In the upper right corner of the file view, click  to open the file editor.
   ![image](https://github.com/SUNYORIED/rdaf/assets/127824222/07253b3a-cf1f-42b1-9fe4-748a73771346)
   Note: Instead of editing and committing the file using the default file editor, you can optionally choose to use the [github.dev code editor](https://docs.github.com/en/codespaces/the-githubdev-web-based-editor) by selecting the  dropdown menu and clicking github.dev. You can also clone 
   the repository and edit the file locally via GitHub Desktop by clicking GitHub Desktop.
   ![image](https://github.com/SUNYORIED/rdaf/assets/127824222/2c0c2b7c-99b9-41a6-b3bf-dad6af899e61)<br>
4. In the text box, make any changes you need to the file.  
5. Above the new content, click **Preview.**
  ![image](https://github.com/SUNYORIED/rdaf/assets/127824222/c7f995a0-d538-41f5-bf7a-fea3924aca08)
6. Click **Commit changes...**
7. In the "Commit message" field, type a short, meaningful commit message that describes the change you made to the file. 
8. If you have more than one email address associated with your account on GitHub.com, click the email address drop-down menu and select the email 
   address to use as the Git author email address. Only verified email addresses appear in this drop-down menu. If you enabled email address privacy, 
   then a no-reply will be the default commit author email address. For more information about the exact form the no-reply email address can take, see "[Setting your commit email address](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address)."
  ![image](https://github.com/SUNYORIED/rdaf/assets/127824222/b3ecee5d-d2b8-4ebe-bb71-4652c4559f6b)
9. Below the commit message fields, decide whether to add your commit to the current branch or to a new branch. The simplest approach is to commit directly to your current branch.  (Note GitHub best practices for collaborating on code suggest using a separate branch. A full explanation of this is out of the scope for this guide but for more information, see "[Creating a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request).") 
10. Click **Commit changes** 

> [!TIP]
> If the tool does not load at the GitHub pages site after you have committed a chance to the graph.jsonld file, there is likely a problem with the file.  
> Use a validator (e.g. such as at the https://json-ld.org/playground/) to investigate the errors.

### **<u>Submit your changes to the SUNY ORIED Repository.**
If you want to submit changes you have made in your own repository back to the source SUNYORIED rdaf repository for consideration for inclusion, you should issue a [Pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request).


