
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

> [!TIP]
> If you're interested in deploying your own version of this tool, the instructions below provide a quick guide on how to do so via built-in GitHub functionality for hosting the tool, as well as some guidance on how to edit the underlying JSON-LD file that contains the mappings between the RDaF and the extensions.  

## Deploying a Fork of the RDaF Explorer Repository

* ### **<u>Fork the Repository** :</u><br/>
1.  On GitHub.com, navigate to the GitHub repository.<br/>
2. In the top-right corner of the page, click **Fork**.<br/>
   ![fork-button (1)](https://github.com/SUNYORIED/rdaf/assets/127824222/bcf0c139-e379-41f0-a7b3-3f7268fd82e7)<br />
3. Under "Owner," select the dropdown menu and click an owner for the forked repository.<br/>
4. By default, forks are named the same as their upstream repositories. Optionally, to further distinguish your fork, in the "Repository name" field, 
   type a name. <br/>
5. Optionally, in the "Description" field, type a description of your fork. <br/>
6. Optionally, select Copy the **DEFAULT branch only**. <br/><br/>
   For many forking scenarios, such as contributing to open-source projects, you only need to copy the default branch. If you do not select this 
   option, all branches will be copied into the new fork.<br/><br/>
7. Click **Create fork**.
  
* ### **<u>Publishing your own webpage from your repository :</u>**<br><br>
1. Make sure the branch you want to use as your publishing source already exists in your repository.<br>
2. On GitHub, navigate to your site's repository. <br>
3. Under your repository name, click **Settings**. If you cannot see the "Settings" tab, select the  dropdown menu, then click Settings.<br>
   ![repo-actions-settings](https://github.com/SUNYORIED/rdaf/assets/127824222/b93e9b0c-b1e7-4f6c-8c5a-55faf870fe0d)<br>
4. In the "Code and automation" section of the sidebar, click **Pages.**<br>
5. Under "Build and deployment", under "Source", select **Deploy from a branch.**<br>
6. Under "Build and deployment", use the branch dropdown menu and select a publishing source.  Choose "main" to deploy from the main branch.<br>
   ![image](https://github.com/SUNYORIED/rdaf/assets/127824222/c6ad15a9-a59c-4906-95ee-e07b0d017035)<br>
7. Use the root directory.<br>
   ![image](https://github.com/SUNYORIED/rdaf/assets/127824222/215887b4-47aa-4b35-80c2-c283cbbb0bdc)<br>
8. Click **Save**.

## Modifying the RDaF Mappings File

* ### **<u>Edit the JSON-LD graph and commit the changes to your repository.</u><br><br>**

The instructions below provide guidance on how to use GitHub to edit the graph.jsonld file that drives the RDaF explorer tool.  

For a full guide to working with JSON-LD data, please refer to [JSON-LD Guide](https://json-ld.org/). 

1. In your repository, browse to the **graph.jsonld** file. Path: (rdaf/data/jsonld/graph.jsonld).<br>
 ![image](https://github.com/SUNYORIED/rdaf/assets/127824222/6e3f1ef5-f825-4cbc-ab09-301f7014a7d3)<br>
3. In the upper right corner of the file view, click  to open the file editor.<br>
   ![image](https://github.com/SUNYORIED/rdaf/assets/127824222/07253b3a-cf1f-42b1-9fe4-748a73771346)<br>
   Note: Instead of editing and committing the file using the default file editor, you can optionally choose to use the [github.dev code editor](https://docs.github.com/en/codespaces/the-githubdev-web-based-editor) by selecting the  dropdown menu and clicking github.dev. You can also clone 
   the repository and edit the file locally via GitHub Desktop by clicking GitHub Desktop.<br>
   ![image](https://github.com/SUNYORIED/rdaf/assets/127824222/2c0c2b7c-99b9-41a6-b3bf-dad6af899e61)<br>
4. In the text box, make any changes you need to the file.<br>
5. Above the new content, click **Preview.**<br>
  ![image](https://github.com/SUNYORIED/rdaf/assets/127824222/c7f995a0-d538-41f5-bf7a-fea3924aca08)
6. Click **Commit changes...**
7. In the "Commit message" field, type a short, meaningful commit message that describes the change you made to the file. You can attribute the commit to more than one author in the commit message. For more information, see "[Creating a commit with multiple authors](https://docs.github.com/en/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/creating-a-commit-with-multiple-authors)."<br>
8. If you have more than one email address associated with your account on GitHub.com, click the email address drop-down menu and select the email 
   address to use as the Git author email address. Only verified email addresses appear in this drop-down menu. If you enabled email address privacy, 
   then a no-reply will be the default commit author email address. For more information about the exact form the no-reply email address can take, see "[Setting your commit email address](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address)."<br>
  ![image](https://github.com/SUNYORIED/rdaf/assets/127824222/b3ecee5d-d2b8-4ebe-bb71-4652c4559f6b)<br>
9. Below the commit message fields, decide whether to add your commit to the current branch or to a new branch. If your current branch is the default 
   branch, you should choose to create a new branch for your commit and then create a pull request. For more information, see "[Creating a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)."<br>
   ![image](https://github.com/SUNYORIED/rdaf/assets/127824222/851625cd-a9f9-4466-b208-065bc0c28e4a)<br>
10. Click **Commit changes** or **Propose changes**.






