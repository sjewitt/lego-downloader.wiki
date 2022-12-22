In order to actually download and store the flagged plans, the fetcher must be run - either manually, or have the looping shell file running to trigger the fetcher periodically to check for any new flagged items.

# Starting the fetcher shell file

For *nix based OS, open a terminal in the root of the deployment, and run the following:

`$ ./fetch.sh`

This will run the shell file to periodically call the underlying python fetcher script. If there are items flagged fro download, hey will be processed, otherwise the python file will simply exit until the next iteration.

![image](https://user-images.githubusercontent.com/6630247/209176759-1354792b-43ff-4fcb-b46f-ca4f2d804b2a.png)
