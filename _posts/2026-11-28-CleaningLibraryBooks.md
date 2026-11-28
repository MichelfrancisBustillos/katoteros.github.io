---
title: Cleaning Existing Library Books in BookOrbit
categories: [Media Management]
tags: [media, books, ebooks, library, bookorbit, audiobooks]
---

## Creating a Smart Scope in BookOrbit

A Smart Scope is a saved search that allows you to filter and organize your library based on specific criteria. To create a Smart Scope for books that need cleaning, follow these steps:

1. Click the '+' button in the Smart Scopes section of the left sidebar

    ![New Smart Scope Button](../assets/img/2026-11-28-CleaningLibraryBooks/NewSmartScope+.png)
2. Enter a name for the new Smart Scope, such as "Books to Clean"
3. Choose an icon for the Smart Scope
4. Leave "Visible to all users" and "Sync to Kobo" unchecked
5. Click "Create"

    ![Name new Smart Scope and Create](../assets/img/2026-11-28-CleaningLibraryBooks/CreatingNewSmartScope.png)
6. Click "Configure SmartScope"

    ![Configure Smart Scope](../assets/img/2026-11-28-CleaningLibraryBooks/ConfigureSmartScope.png)
7. Click "Build from scratch"

    ![Build from Scratch](../assets/img/2026-11-28-CleaningLibraryBooks/BuildFromScratch.png)
8. Click "Add filter"

    ![Add Filter](../assets/img/2026-11-28-CleaningLibraryBooks/AddFilter.png)
9. Choose the filters you would like to use. For example:
    - **Library**: Choose the library(ies) you want to clean (e.g., "Fiction", "Non-Fiction")
        *Note*: It is recommended to clean Comic library books separately, as they may have different metadata requirements.
    - **Metadata Score**: Choose a score threshold to filter out books that are already well-maintained (e.g., 80 or higher)
10. Click "Save changes" to save the Smart Scope

    ![Save Changes](../assets/img/2026-11-28-CleaningLibraryBooks/SaveChanges.png)

## Cleaning eBooks/Audiobooks in BookOrbit

1. Navigate to the Smart Scope you created for books that need cleaning
2. Select a book from the list to open its details page
3. Click "Edit Metadata" at the top of the page
4. Review existing metadata
    *Note*: If the book has a metadata score of 80 or higher, it may not require cleaning. However, if the score is lower, consider updating the metadata to improve its quality.
5. Click "Auto-fill" to automatically populate the metadata fields
    ***WARNING***: Auto-fill occationally fills in incorrect information. Always review the auto-filled metadata for accuracy.
6. Review the auto-filled metadata and make any necessary adjustments
    *Note*: Ensure that the title, author, and book cover are accurate and complete. If the book is part of a series, make sure to include the series name and number.
    Hardcover provider ID /must/ be filled in for all ebooks, and Audible or iTunes provider IDs should be filled in for audiobooks. For books with both eBook and audiobook versions, you will likely need to perform a manual search to find the audiobook Metadata, see the If [Auto-fill does not pull correct/complete metadata](#if-auto-fill-does-not-pull-correctcomplete-metadata) section below for instructions on how to do this.

    ![Provider ID Fields](../assets/img/2026-11-28-CleaningLibraryBooks/ProviderIDs.png)
7. Click "Save" to save the updated metadata

    ![AutoFill Metadata](../assets/img/2026-11-28-CleaningLibraryBooks/AutoFillMetadata.png)

### If Auto-fill does not pull correct/complete metadata

1. Click "Search"

    ![Search Button](../assets/img/2026-11-28-CleaningLibraryBooks/Search.png)
2. If not automatically filled, enter the book's title and author in the search fields
3. Select the correct book from the search results (usually under best match)
    *Note*: Hardcover metadata is preferred for eBooks, and Audible or iTunes metadata is preferred for audiobooks. If the book has both eBook and audiobook versions, you may need to perform the search twice, to find the correct metadata for each version. Be sure to click "Save" between each search.
4. Click "Use all..." to apply the selected metadata to the book
**OR**
5. Click "Use" beside individual metadata fields to apply only specific metadata to the book
6. Click "Apply ... changes" to save the updated metadata

    ![Use All Metadata](../assets/img/2026-11-28-CleaningLibraryBooks/UseAllMetadata.png)
7. Click "Save" to save the updated metadata

    ![Save Metadata](../assets/img/2026-11-28-CleaningLibraryBooks/SaveMetadata.png)

## Merging Duplicate Books in BookOrbit

1. Open the book you would like to merge into another book
2. Select the three dots below the book cover
3. Click "Merge with another book"

    ![Merge into Another Book](../assets/img/2026-11-28-CleaningLibraryBooks/MergeIntoAnotherBook.png)
4. Search for the book you would like to merge into
5. Select the correct book from the search results
6. Click "Next"

    ![Select Book to Merge Into](../assets/img/2026-11-28-CleaningLibraryBooks/SelectBookToMergeInto.png)
7. Choose the book to keep
8. Click "Review merge"

    ![Review Merge](../assets/img/2026-11-28-CleaningLibraryBooks/ReviewMerge.png)
9. Review the metadata and select which fields to keep from each book
10. Click "Merge ... books" to complete the merge process

    ![Merge Books](../assets/img/2026-11-28-CleaningLibraryBooks/MergeBooks.png)

## Moving Books to a Different Library in BookOrbit

1. Open the book you would like to move to a different library
2. Select the three dots below the book cover
3. Select "Move to library"

    ![Move to Another Library](../assets/img/2026-11-28-CleaningLibraryBooks/MoveToAnotherLibrary.png)
4. Select the library you would like to move the book to
5. Click "Continue"

    ![Select Library to Move To](../assets/img/2026-11-28-CleaningLibraryBooks/SelectLibraryToMoveTo.png)
