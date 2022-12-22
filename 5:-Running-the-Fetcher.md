In order to actually download and store the flagged plans, the fetcher must be run - either manually, or have the looping shell file running to trigger the fetcher periodically to check for any new flagged items.

# Starting the fetcher shell file

For *nix based OS, open a terminal in the root of the deployment, and run the following:

`$ ./fetch.sh`

This will run the shell file to periodically call the underlying python fetcher script. If there are items flagged fro download, they will be processed, otherwise the python file will simply exit until the next iteration.

![image](https://user-images.githubusercontent.com/6630247/209176996-def96397-8806-46fd-93f0-e5921814d49f.png)

The above image shows the three items flagged for retrieval in step 4 being retrieved. They are now available for download via the web interface under the STORED menu item.