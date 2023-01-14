headers = {
        "X-GitHub-Api-Version": "2022-11-28",
        "Accept": "application/vnd.github+json",
        "User-Agent": "conda-forge/admin-requests",
        "Authorization": f"Bearer {os.environ['GITHUB_TOKEN']}",
    }

    # NOTE: This check is unauthenticated and might run into rate limiting issues
    # with high volumes. If that happens, a token would be needed (see requests.patch() below).
    r = requests.get(
        f"https://api.github.com/repos/{owner}/{repo}",
        headers=headers,
@@ -35,7 +35,6 @@ def archive_repo(owner, repo, archive=True, check_only=False):
    elif check_only:
        return

    headers["Authorization"] = f"Bearer {os.environ['GITHUB_TOKEN']}"
    r = requests.patch(
        f"https://api.github.com/repos/{owner}/{repo}",
        headers=headers,