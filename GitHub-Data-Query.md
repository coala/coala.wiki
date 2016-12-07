To get a list of repositories having `.coafile` at the root of the project, following SQL can be used:
```
SELECT
  repo_name,
  path
FROM
  [bigquery-public-data:github_repos.files]
WHERE
  path='.coafile'
```
Note: It will include forks of coala repositories as well.