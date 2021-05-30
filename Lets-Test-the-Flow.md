:sunrise: Test the implementation 

- Create a new repo inside the organization .
- Ensure to select add Readme option ,to ensure that the repo comes up with a branch.
![](https://github.com/RahulMR42/GITHub-Branch-Protector/blob/main/wiki-images/create_repo.PNG)

:eyeglasses: Validate the functionality 

- Check the branch protection rule addition for new repo via Settings>Branches>Branch protection rules
- A rule must be visible with the branch name.
![](https://github.com/RahulMR42/GITHub-Branch-Protector/blob/main/wiki-images/branch_protection_rules.PNG)
- A new issue will be visible with the correct messages under the issue tab.
![](https://github.com/RahulMR42/GITHub-Branch-Protector/blob/main/wiki-images/new-issue.PNG)

:star2: Tail end 

- GIT HUB webhook events can be enhanced in many ways ,use the GIT HUB official documentations to know more about [webhooks](https://docs.github.com/en/developers/webhooks-and-events/webhooks/about-webhooks).
- Refer the official example [here](https://docs.github.com/en/rest/reference/repos#update-branch-protection) about update branch protection to make use of different possible restrictions.
- Incase of certain rules if they are in preview mode (https://docs.github.com/en/rest/overview/api-previews#:~:text=API%20previews%20let%20you%20try,developer%20blog%20without%20advance%20notice),must need to use the appropriate headers.
- Ngork forwarding URL will change upon a restart or new start of Ngork free version ,ensure to update the same or use another listner-translator.
- Fast API - Uvicorn combination will also provide a heavy opportunity to enhance and manage other type of events and APIs.
- Fell free to raise an issue incase of any more queries.