GIT HUB Branch Protection using Python
-----------------------------------------
![GitHub Pipenv locked Python version](https://img.shields.io/github/pipenv/locked/python-version/RahulMR42/GITHub-Branch-Protector) ![GitHub Pipenv locked dependency version](https://img.shields.io/github/pipenv/locked/dependency-version/RahulMR42/GITHub-Branch-Protector/fastapi)

A pythonic webservices to react based on GIT HUB Organizational events and add protection rule to GIT HUB Branches.Once done update the user via an issue and notified with '@' tagging.


:white_check_mark: Python 3 :white_check_mark: FAST API :white_check_mark:GITHub Webhook :white_check_mark:Uvicorn

:eight_spoked_asterisk: Objective:

- A pythonic way to act based on [GIT HUB webhook events](https://docs.github.com/en/developers/webhooks-and-events/webhooks/about-webhooks#events) and add GitHub [branch protection rules](https://docs.github.com/en/rest/reference/repos#update-branch-protection).
- Powerfull lightweight and scalable api using [FAST API](https://fastapi.tiangolo.com/).
- Create an issue and notify the user with '@' tagging by leaveraging [GIT HUB APIs](https://docs.github.com/en/rest/reference/issues#create-an-issue).
- It also provide a scalable asynchronous gatway interface powered to expose the api using [Uvicorn.](https://www.uvicorn.org/)
  
