# Queue management

The list is now effectively a queue. In order to download something, we need two things:

 - 1: One or more entries flagged as ready to download
 - 2: the `fetcher.py` python script needs to be run

## Flag entries for download
Simply check the relevant checkbox(es). This will tell the system that this item should be processed for download. Note that you can filter the list by PENDING - that is, items flagged for download, but not yet retrieved:



Additionally, you can pass a filter to find particular set numbers

## Fetch flagged entries