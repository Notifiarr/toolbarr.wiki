So you want to move your starr library to a new machine but not sure how to make it find your content? Toolbarr can help!

The DB Migration tool allows you to edit the starr.db database file to update item paths to a new root folder. This allows you to convert from Windows to Linux or vice versa. This page provides a short tutorial on how I migrated my Radarr Library from Linux to Windows. The process is the same for any starr app, and for macOS.

- First, go into Radarr and make a database backup. System -> Backup -> Backup Now

![Screen Shot 2023-03-30 at 4 47 39 PM](https://user-images.githubusercontent.com/2402929/228988977-3f27897d-3813-4977-a713-02bbeccda8bb.png)

- Copy that backup file to your computer. Unzip it.
  - **Ensure this is local and not over a network drive**
- Open Toolbarr. Navigate to Radarr.

![Screen Shot 2023-03-30 at 4 51 23 PM](https://user-images.githubusercontent.com/2402929/228989345-29e48cf7-802e-4ea1-905c-bf4188cf9c7f.png)

- We're going to add a new instance. Right now, the URL doesn't matter.
- Click DB Path to open the file browser, navigate to the db file you copied from Radarr and select it.

![Screen Shot 2023-03-30 at 4 54 52 PM](https://user-images.githubusercontent.com/2402929/228989723-dd6656c8-2a80-4d90-a705-cda00b41092a.png)

- Save it and click DB Tools. You should see something like this:

![Screen Shot 2023-03-30 at 4 57 02 PM](https://user-images.githubusercontent.com/2402929/228989978-2732722e-4b62-4fb3-8ab7-7a9a5e48d58b.png)

And this is where I'll take a moment to explain. I have two root folders. One is old and still has a few items linked to it. We're going to clean that up while we're here. In fact let's do that first. Click delete, and then click Yes.

![Screen Shot 2023-03-30 at 4 59 14 PM](https://user-images.githubusercontent.com/2402929/228990204-f4ac3a22-76b2-407b-ae79-99b175bfb519.png)

- Now we have more invalid paths. No bother, we'll fix that too.

![Screen Shot 2023-03-30 at 5 00 41 PM](https://user-images.githubusercontent.com/2402929/228990367-56de9f09-4b2e-401e-9743-ec6ad3fd335f.png)

- Next let's change the root folder to the new path on the new Windows server. Click Change.
- Enter the new path and click save.
- If you have a lot of movies it might take a minute or two. 
- A progress bar displays while it updates multiple tables.

![Screen Shot 2023-03-30 at 5 02 09 PM](https://user-images.githubusercontent.com/2402929/228990574-0abe5f79-f772-4e31-b6ec-ea78d564e3ca.png)

- Now let's fix the invalid paths. Click on Movies.

![Screen Shot 2023-03-30 at 5 19 01 PM](https://user-images.githubusercontent.com/2402929/228992294-62e95550-d047-4b1f-8c79-f6de25264a2c.png)

- Scroll to the bottom, click Select All and Save Selected.

![Screen Shot 2023-03-30 at 5 19 59 PM](https://user-images.githubusercontent.com/2402929/228992336-22fa50fc-f099-45d6-a155-628f17717a99.png)

- Looking better. Let's do the other two.

![Screen Shot 2023-03-30 at 5 20 33 PM](https://user-images.githubusercontent.com/2402929/228992397-d4e03525-2ef9-45a8-a6b1-204d2be545cc.png)

- It even fixes import list paths.

![Screen Shot 2023-03-30 at 5 22 24 PM](https://user-images.githubusercontent.com/2402929/228992650-aa463314-8eda-480b-97bf-16a427178708.png)

- And when you're done it should look nice and clean.

![Screen Shot 2023-03-30 at 5 23 04 PM](https://user-images.githubusercontent.com/2402929/228992694-a5321b60-824d-4f5c-a2f9-53724bdc922b.png)

- At this point you can load the radarr.db file into the new Radarr running on Windows.