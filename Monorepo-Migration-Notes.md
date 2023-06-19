
<img width="981" alt="Adding new remotes" src="https://github.com/cortex-command-community/Cortex-Command-Community-Project-Source/assets/73866773/6f29db7f-5940-4fa7-b995-12af09376914">
<img width="978" alt="Adding Data remote" src="https://github.com/cortex-command-community/Cortex-Command-Community-Project-Source/assets/73866773/8fc40d70-fab9-4e25-9d73-193d10dc9bea">
<img width="981" alt="Adding Source remote" src="https://github.com/cortex-command-community/Cortex-Command-Community-Project-Source/assets/73866773/c5f479c9-173e-40ae-b772-1ed50d269254">
<img width="978" alt="Remotes example" src="https://github.com/cortex-command-community/Cortex-Command-Community-Project-Source/assets/73866773/0ec8e51f-8be3-4020-be7c-2e9bd3e50d62">

```sh

USAGE="Usage: transferIssues <source-repo> <destination-repo> \n\nInputs:
    \n\tsource-repo     [HOST/]OWNER/REPO
    \n\ttarget-repo     [HOST/]OWNER/REPO
"
# --- Option processing --------------------------------------------
if [ $# != 2 ] ; then
    echo -e $USAGE
    exit 1;
fi

gh issue list -s all -L 500 -R $1 --json number | \
    jq -r '.[] | .number' | \
    xargs -I% gh issue transfer % $2
```


Sources:

Merging two Git Repositories 
https://stackoverflow.com/questions/1425892/how-do-you-merge-two-git-repositories

Bulk Issue Migration
https://jloh.co/posts/bulk-migrate-issues-github-cli/