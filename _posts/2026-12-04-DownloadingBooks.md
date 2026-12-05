---
title: Downloading New eBooks and Audiobooks Using Shelfmark and BookOrbit
categories: [Media Management]
tags: [media, books, ebooks, library, shelfmark, bookorbit, audiobooks]
---

## Overview

This guide will walk you through the process of downloading new eBooks and Audiobooks using the Shelfmark platform.

## Downloading With Shelfmark

1. Log in to your Shelfmark account using Authentik
2. Select the content you would like to search for (eBooks or Audiobooks)
3. Enable "Combined" to search for both types of content simultaneously.
4. Enter the title, author, or ISBN of the book you are looking for in the search bar.
5. Click the "Search" button to view the results.

    ![Searching](../assets/img/2026-12-04-DownloadingBooks/Searching.png)
6. Click "Get" below the book you want to download.

    ![Get Book](../assets/img/2026-12-04-DownloadingBooks/GetBook.png)
7. Select the source result you would like to download.
   > Finding source results may take some time, so please be patient.
   {: .prompt-tip }
   Books typically return many search results, review the following before selecting one:
   - Title and Author: Ensure the book title and author match the book you are looking for.
   - Format:
     - For eBooks: Ensure the format is "EPUB" where possible. "MOBI" is also acceptable, but "PDF" should be avoided unless it is the only option available.
     - For Audiobooks: Ensure the format is "M4B" where possible. "MP3" is also acceptable, but "WAV" should be avoided unless it is the only option available.
   - Download Count: The higher the download count, the more likely it is that the source result is a good copy of the book.

    ![Source Results](../assets/img/2026-12-04-DownloadingBooks/SourceResults.png)
8. The book will appear in the Download queue.
   You may request multiple books at once, but only three books will download at a time. The rest will be queued and downloaded as the previous books finish downloading. If a download fails, it will be retried up to three times before being marked as failed. If a download fails, you may try to download the book again from a different source result.

    ![Download Queue](../assets/img/2026-12-04-DownloadingBooks/DownloadQueue.png)
   - For Audiobooks: If you see "0 seeds" in the download queue, it means that the audiobook is not currently available for download. You may try to download the book again from a different source result. Please click the red stop button to cancel the downlaod if it is stuck at "0 seeds" for an extended period of time.

    ![Audiobook with 0 seeds](../assets/img/2026-12-04-DownloadingBooks/Audiobook0Seeds.png)

## Filing Downloaded Books in BookOrbit

1. Once a book as finished downloading, it will appear in the "Library Dock" section of BookOrbit. Click the "Library Dock" button to view the downloaded books.
    > Note: If you do not see the "Library Dock" button, please contact an administrator to ensure that you have the correct permissions to view the Library Dock.
    {: .prompt-tip }

    ![Library Dock](../assets/img/2026-12-04-DownloadingBooks/LibraryDock.png)
2. Review the downloaded book for accuracy.
   - Duplicate Books: If a book with the same title and author already exists in the library, a tool tip will appear. Do not proceed until the new book substantially improves upon the existing book. For example:
     - A newer edition
     - A more preferred format (e.g., EPUB instead of PDF, or M4B instead of MP3)
     - A more complete version (e.g., a book with illustrations instead of a text-only version)

    If proceeding with a duplicate book, please ensure that the new book is merged into the existing book to avoid duplicates in the library. See [Merging Duplicate Books in BookOrbit]({% link _posts/2026-11-28-CleaningLibraryBooks.md %}#merging-duplicate-books-in-bookorbit).

    - Metadata Match: Ensure that the auto-filled metadata match score is 80% or higher. If the metadata score is low, please DO NOT click "Apply" and update the metadata after filing to ensure that it is accurate and complete. See [If Auto-fill does not pull correct/complete metadata]({% link _posts/2026-11-28-CleaningLibraryBooks.md %}#if-auto-fill-does-not-pull-correctcomplete-metadata).
3. Click "Apply" to apply auto-filled metadata.
4. Click "Set destination" to select the destination library.

    ![New Dock Entry](../assets/img/2026-12-04-DownloadingBooks/NewDockEntry.png)
5. Click "File" to file the book in the selected library.

    ![File Book](../assets/img/2026-12-04-DownloadingBooks/FileBook.png)

If you downloaded a book in error, or would like to discard a duplicate, click the small trash can icon.

![Trash Can](../assets/img/2026-12-04-DownloadingBooks/TrashCan.png)
