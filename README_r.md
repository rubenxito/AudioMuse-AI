# audiomuse_r_v.1

# update from upstream repo
Handling Updates
If the original creator updates their app and you want those changes:
Commit your current work.
Switch to your local main branch: git checkout main
Pull from the original: git pull upstream main
Merge those into your custom branch: git checkout my-custom-feature -> git merge main

    git checkout main
    git pull upstream main
    git checkout my-custom-feature
    git merge main