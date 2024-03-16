# GitHub workflows

GitHub [workflows](https://docs.github.com/en/actions/using-workflows) are useful for automating various tasks (e.g., labelling issues when someone is assigned to them, etc.). A workflow has a few important parts: the name, [trigger](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows), and the job (or jobs).  

This repository has following workflows:
- [Add to project](#add-to-project) - [file](https://github.com/os-deib/contributor-handbook/blob/main/.github/workflows/add-to-project.yml)


## Add to project

This workflow adds all new issues to the [Contributor Handbook Project](https://github.com/orgs/os-deib/projects/2/views/1).

### Important parts of this workflow

The name
```
name: Add issues to GitHub project
```

The trigger:
```
on:
  issues:
    types: [opened]
```

The job:
```
  add-to-contributor-handbook-project:
    name: Add issues to Contributor handbook project
    runs-on: ubuntu-latest
    steps:
      - uses: actions/add-to-project@v0.5.0
        with:
          # https://github.com/marketplace/actions/add-to-github-projects
          project-url: https://github.com/orgs/os-deib/projects/2/views/1
          github-token: ${{ secrets.ADD_TO_PROJECT }}
```

This job uses third-party action ['actions/add-to-project@v0.5.0`](https://github.com/actions/add-to-project), which is specifically created to add issues to projects. We still can not control which column of a project board the issue is added to, but that's GitHub's limitation.

The job also uses GitHub token `secrets.ADD_TO_PROJECT`, which is created as a personal token and lives in [@zzap](https://github.com/zzap)'s profile. The reason the personal token was used instead of [Automatic GitHub Token](https://docs.github.com/en/actions/security-guides/automatic-token-authentication) is that the automatic token does not have enough permissions for this kind of workflow. The personal one was created with permissions over the repository, workflow, and projects. It can be reused for any other workflow, just copy/paste `${{ secrets.ADD_TO_PROJECT }}` where needed.

Examples of useful workflows:
- **Auto-assign comment author if the comment contains a specific word (e.g. `/assign`).** This is useful for open source projects because regular GitHub user (who is not a member of GitHub organisation) can not self-assign the issue. Also, users with access can not assign a non-member unless this user has interacted with the issue in some way (e.g. post a comment or open the issue). This makes a huge bottleneck for contribution, especially at Contributor Days so having a way for people to assign themselves is very useful. The Documentation team has an example [here](https://github.com/WordPress/Documentation-Issue-Tracker/blob/main/.github/workflows/actions-when-commented.yml#L62-L76). The action used there has limitations and is not ideal, but it does the job.