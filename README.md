# C# Live Project (The Tech Academy)

## Project Overview

**Role**: Full-Stack Developer

**Tech Stack**: C#, ASP.NET MVC, Entity Framework, SQL Server LocalDB, Razor, HTML/CSS, Bootstrap, JavaScript/jQuery, Git, Azure DevOps, Visual Studio

TheatreCMS3 is a content management system for Theatre Vertigo, a theatre company in Portland. It lets the company manage its productions, blog and rentals through one website. The project is split into areas (Productions, Blog and Rentals), and each developer works on stories inside one area. I worked mainly in the **Rentals** area, building the RentalHistory, RentalPhoto, Rental and RentalRequest features from the database model through to the finished, styled pages.

The project ran in two-week sprints using Agile/Scrum. We picked up user stories from an Azure DevOps board, worked on each one in its own feature branch, and had daily stand-ups to share progress and blockers. Every story had to follow the project's style guide: a fixed colour palette, one stylesheet per area, no global Bootstrap overrides, no `<br>` for spacing, and a `.[model]-[page]--[element]` class-naming convention.

## Core Technologies

- **Back end**: C#, ASP.NET MVC 5 (.NET Framework 4.7.2)
- **Database**: SQL Server LocalDB with Entity Framework 6 (code-first, migrations)
- **Front end**: Razor views, HTML, CSS (custom properties), Bootstrap
- **Scripting**: JavaScript and jQuery
- **Version control and project management**: Git, Azure DevOps (Repos and Boards), Visual Studio Team Explorer

## Key Features

- Home page and Sign-In page styling that uses a shared set of font and colour variables
- RentalHistory: a model with full CRUD pages, styled forms, and an Index table with damage icons, action dropdowns and client-side sorting
- RentalPhoto: a model with full CRUD pages, image upload stored in the database as `byte[]`, and a controller action that serves images back
- A responsive card grid for rental photos, with a hover overlay for Edit/Delete and cards that link to the Details page
- A live jQuery search that filters rental photos by name or details
- Rental: one base model with Equipment and Room child classes stored in a single table, and forms that adapt to the chosen type
- RentalRequest: a model with time calculations, linked to rentals through a one-to-many relationship with a multi-select
- An accordion of rental requests, sorted by start date, showing the time left or the time until each rental starts
- A toggle between current and expired requests, and a survey prompt on the last day of a rental

## User Stories

1. [Home Page Re-styling](#home-page-re-styling)
2. [RentalHistory Model and CRUD Pages](#rentalhistory-model-and-crud-pages)
3. [RentalHistory Create and Edit Styling](#rentalhistory-create-and-edit-styling)
4. [RentalHistory Index Table](#rentalhistory-index-table)
5. [RentalHistory Index Sorting](#rentalhistory-index-sorting)
6. [RentalPhoto Model and CRUD Pages](#rentalphoto-model-and-crud-pages)
7. [Photo Upload and Retrieval](#photo-upload-and-retrieval)
8. [RentalPhoto Create and Edit Styling](#rentalphoto-create-and-edit-styling)
9. [RentalPhoto Index Cards](#rentalphoto-index-cards)
10. [RentalPhoto Details and Delete Pages](#rentalphoto-details-and-delete-pages)
11. [RentalPhoto Index Search](#rentalphoto-index-search)
12. [RentalRequest Model and CRUD Pages](#rentalrequest-model-and-crud-pages)
13. [Rental Model with Inheritance](#rental-model-with-inheritance)
14. [RentalRequest Constructor and Time Methods](#rentalrequest-constructor-and-time-methods)
15. [Linking Rentals to Requests](#linking-rentals-to-requests)
16. [RentalRequest Index Accordion](#rentalrequest-index-accordion)
17. [Request Sorting and Expired Toggle](#request-sorting-and-expired-toggle)
18. [Survey Prompt](#survey-prompt)
19. [Rental and RentalRequest Page Styling](#rental-and-rentalrequest-page-styling)

### Home Page Re-styling

My first task was to get familiar with the project. I worked on improving the home page and navigation bars. The site used several fonts loaded in different ways, including one that wasn't used anywhere. I moved all the fonts to self-hosted web font files loaded with `@font-face`, removed the unused one, and defined them as CSS variables next to the existing colour palette. That way, every later page could use the same fonts without repeating font names.

```css
/* font variables, defined once in Site.css and reused across the site */
:root {
    --font-deco: 'Broadway', serif;      /* decorative titles */
    --font-heading: 'Oswald', sans-serif; /* headings, labels, buttons */
    --font-body: 'PT Sans', sans-serif;   /* body text */
}
```

I then restyled the navbars and gave the home page an asymmetrical card layout.

![Restyled home page](images/home-page.png)

### RentalHistory Model and CRUD Pages

This was my first back-end story: create a `RentalHistory` entity in the Rentals area, add it to the database, and scaffold its CRUD (Create, Read, Update, Delete) pages. I wrote the model with data annotations, so that the database requires a rental name and the pages show friendly labels.

```csharp
public class RentalHistory
{
    public int RentalHistoryId { get; set; }   // primary key (EF convention: ClassName + Id)

    [Display(Name = "Rental Damaged")]
    public bool RentalDamaged { get; set; }

    [Display(Name = "Damages Incurred")]
    public string DamagesIncurred { get; set; }

    [Required]                                 // NOT NULL in the database
    public string Rental { get; set; }
}
```

After adding a `DbSet` to the `ApplicationDbContext`, I created the table with `Add-Migration` and `Update-Database`, and checked it in SQL Server Object Explorer. I then scaffolded the controller and views.

The scaffolder had quietly upgraded Entity Framework in the project file but not in `packages.config`, so the two disagreed. I found the mismatch by reviewing the diff before committing, and downgraded the package back to the version the team uses. Since then I always check the diff after scaffolding.

### RentalHistory Create and Edit Styling

The next story was to make the Create and Edit forms match a design GIF. I rebuilt the scaffolded Bootstrap 3 markup with Bootstrap 4's `form-row`, and kept all the custom styles in the Rentals area stylesheet.

The story also had a jQuery requirement: the label of the damages field reads "Notes" while the checkbox is unticked, and switches to "Damages Incurred" when it's ticked. The area script loads on every Rentals page, so I added a guard that returns early on pages without the checkbox.

```javascript
$(function () {
    var $damaged = $('#RentalDamaged');
    var $label = $("label[for='DamagesIncurred']");

    //loads on every Rent page, do nothing if no checkbox
    if ($damaged.length == 0) {
        return;
    }

    //switch between labels
    function updateDamagesLabel() {
        if ($damaged.is(':checked')) {
            $label.text('Damages Incurred');
        } else {
            $label.text('Notes');
        }
    }

    updateDamagesLabel();
    $damaged.on('change', updateDamagesLabel);
});
```

I also brought the labels and buttons in line with the home page typography: uppercase, letter-spaced Oswald instead of a faked bold.

![Label switching from Notes to Damages Incurred](images/rentalhistory-label-switch.gif)

### RentalHistory Index Table

The Index page needed to become a single-column table where each cell showed:
- a red ✖ or green ✔ Font Awesome icon for the damage status
- the rental name as a badge
- the damages text, greyed out when the item wasn't damaged, and cut off with an ellipsis instead of wrapping
- a vertical-ellipsis dropdown with Edit, Details and Delete, shown on hover

Getting the ellipsis to work inside a flex row took some research. The text only truncates if the flex item is allowed to shrink (`min-width: 0`), and the table uses `table-layout: fixed`.

```css
.rentalhistory-index--damages {
    flex: 1;
    min-width: 0;            /* lets a flex item shrink below its text width */
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}
```

I also ran into CSS specificity. My rule to remove the header border did nothing, because Bootstrap's `.table thead th` is more specific than a single class. Using two classes in my selector fixed it, without overriding Bootstrap globally.

![RentalHistory table](images/rentalhistory-index.png)

### RentalHistory Index Sorting

I added a "Sorted by" dropdown in the table header with these options:
- name A–Z
- name Z–A
- damaged first
- undamaged first
- the default (newest first)

Each row carries its id and damage status as `data-` attributes, so jQuery can sort the rows in the browser without reloading the page.

```cshtml
<tr data-id="@item.RentalHistoryId" data-damaged="@item.RentalDamaged.ToString().ToLower()">
```

```javascript
$(function () {
    var $sortSelect = $('#rentalhistory-sort');

    if ($sortSelect.length == 0) {
        return;
    }

    var $tbody = $('.rentalhistory-index--table tbody');

    function getName(row) {
        return $(row).find('.rentalhistory-index--badge').text().trim();
    }

    function compareNames(rowA, rowB) {
        return getName(rowA).localeCompare(getName(rowB), undefined, { sensitivity: 'base' });
    }

    function sortByDate(rowA, rowB) {
        return $(rowA).data('id') - $(rowB).data('id');
    }

    $sortSelect.on('change', function () {
        var sortBy = $(this).val();
        var rows = $tbody.find('tr').get();
        rows.sort(function (a, b) {
            if (sortBy === 'asc') {
                return compareNames(a, b);
            }
            if (sortBy === 'desc') {
                return compareNames(b, a);
            }
            if (sortBy === 'damaged') {
                var damagedA = $(a).data('damaged') ? 1 : 0;
                var damagedB = $(b).data('damaged') ? 1 : 0;

                if (damagedA !== damagedB) {
                    return damagedB - damagedA; // Sort damaged first
                }
                return sortByDate(b, a); //if the same sort by date added (id) from newest to oldest
            }
            if (sortBy === 'undamaged') {
                var damagedA = $(a).data('damaged') ? 1 : 0;
                var damagedB = $(b).data('damaged') ? 1 : 0;

                if (damagedA !== damagedB) {
                    return damagedA - damagedB; // Sort damaged first
                }
                return sortByDate(b, a); //if the same sort by date added (id) from newest to oldest
            }

            return sortByDate(b, a); //if no sorting, then sort by id from newest to oldest
        });

        $tbody.append(rows);

    });
});
```

`compareNames` uses `localeCompare` with `sensitivity: 'base'`, so the sorting ignores upper and lower case. Appending existing rows moves them rather than copying them, so the dropdown menus in each row keep working.

![Sorting rental histories by name and damage status](images/rentalhistory-sorting.gif)

### RentalPhoto Model and CRUD Pages

The RentalPhoto entity stores an actual image. My first version used `byte` for the photo, which is a single number from 0 to 255. I changed it to `byte[]`, which Entity Framework maps to a `varbinary(max)` column.

```csharp
public class RentalPhoto
{
    public int RentalPhotoId { get; set; }

    [Required]
    [Display(Name = "Rental Name")]
    public string RentalsName { get; set; }

    [Display(Name = "Rental Damaged")]
    public bool Damaged { get; set; }

    [Display(Name = "Rental Photo")]
    public byte[] Photo { get; set; }   // stored as varbinary(max)

    public string Details { get; set; }
}
```

### Photo Upload and Retrieval

This story turned the scaffolded pages into working image upload and display. I wrote small helper methods in the controller: one checks that a file was chosen, one checks that it's an image (by content type and extension), and a reusable one converts the upload to `byte[]`.

```csharp
private byte[] ConvertToBytes(HttpPostedFileBase photo)
{
    using (var binaryReader = new BinaryReader(photo.InputStream))
    {
        return binaryReader.ReadBytes(photo.ContentLength);
    }
}
```

Missing or invalid files add a `ModelState` error, so the form comes back with a message instead of crashing. A new record redirects straight to its Details page, so the image can be seen as soon as it's saved.

Editing was the hard part. The scaffolded Edit action marked the whole object as modified. The form doesn't send the photo back, so that would have wiped the image on every edit. When I loaded the existing record to keep the photo, I then got an "entity with the same key is already tracked" error. Both problems were solved by updating the tracked record directly, and only replacing the photo when a new file is uploaded:

```csharp
RentalPhoto existing = db.RentalPhoto.Find(rentalPhoto.RentalPhotoId);

existing.RentalsName = rentalPhoto.RentalsName;
existing.Damaged = rentalPhoto.Damaged;
existing.Details = rentalPhoto.Details;

if (HasFile(photoUpload))                  // no new file -> keep the existing image
{
    existing.Photo = ConvertToBytes(photoUpload);
}

db.SaveChanges();                          // EF saves only what changed
```

To display images, I added a controller action that returns the stored bytes as a file. Views then use it as the `src` of an `<img>`. This keeps the HTML small and lets the browser load images separately.

```csharp
public ActionResult GetPhoto(int id)
{
    RentalPhoto rentalPhoto = db.RentalPhoto.Find(id);
    if (rentalPhoto == null || rentalPhoto.Photo == null)
    {
        return HttpNotFound();
    }
    return File(rentalPhoto.Photo, "image/jpeg");
}
```

```cshtml
<img src="@Url.Action("GetPhoto", new { id = Model.RentalPhotoId })" alt="Photo of @Model.RentalsName" />
```

### RentalPhoto Create and Edit Styling

I restyled the RentalPhoto forms to match the RentalHistory ones. The browser's built-in "Choose file" button can't take Bootstrap classes, so I styled it with the `::file-selector-button` pseudo-element to match the site's buttons. I also replaced Bootstrap's blue focus glow on inputs with the site theme: when clicked, the field turns white with a gold border. The rule is scoped to the form cards, so it doesn't change inputs elsewhere on the site.

```css
.rentalphoto-form--card .form-control:focus {
    color: var(--dark-color);
    background-color: var(--light-color);
    border-color: var(--secondary-color);
    box-shadow: 0 0 0 0.15rem var(--secondary-color);
}
```

![Gold focus effect on a form field](images/rentalphoto-focus.gif)

### RentalPhoto Index Cards

The Index page became a responsive grid of Bootstrap cards. `repeat(auto-fill, minmax(220px, 1fr))` gives four cards per row on a desktop and fewer on smaller screens, with no media queries. Hovering a card darkens the image and shows round Font Awesome Edit and Delete buttons, and clicking anywhere else on the card opens its Details page.

Making the whole card clickable was the tricky part. Wrapping the card in a link isn't valid HTML, because Edit and Delete are links too. I used Bootstrap's `stretched-link`, which stretches the title link over the card.

```css
.rentalphoto-index--overlay {
    position: absolute;
    top: 0; right: 0; bottom: 0; left: 0;
    background-color: rgba(0, 0, 0, 0.45);  /* darkens the image */
    opacity: 0;
    transition: opacity 0.2s;
    z-index: 2;                             /* above the stretched link */
    pointer-events: none;                   /* clicks pass through to the card link... */
}

.rentalphoto-index--overlay-btn {
    pointer-events: auto;                   /* ...except on the Edit/Delete buttons */
}

.rentalphoto-index--card:hover .rentalphoto-index--overlay {
    opacity: 1;
}
```

![Hovering over and opening a photo card](images/rentalphoto-cards.gif)

### RentalPhoto Details and Delete Pages

I styled the Details and Delete pages to match the rest of the area, and added Font Awesome icons to their buttons. `Html.ActionLink` can't contain HTML, so I wrote these links as `<a>` tags with `Url.Action`. On the Delete page, the delete button had to be a real submit button. A link only sends a GET request, which just reloads the confirmation page. The actual deletion happens in the POST action, protected by the anti-forgery token. While testing I also added a null check, so deleting a record that no longer exists returns "not found" instead of crashing.

### RentalPhoto Index Search

The next story was a search bar on the right of the Index page, to find rentals by name or by a word in their details. Rentals that don't match are hidden, and if nothing matches, the whole section is hidden and a message is shown. Details isn't shown on the cards, so each card carries its searchable text in a `data-search` attribute. jQuery then filters the cards as the user types.

```cshtml
<div class="card rentalphoto-index--card"
     data-search="@((item.RentalsName + " " + item.Details).ToLower())">
```

```javascript
$(function () {
    var $searchInput = $('#rentalphoto-search');
    var $searchKeys = $('data-search');

    if ($searchInput.length == 0) {
        return;
    }

    var $grid = $('.rentalphoto-index--grid');
    var $cards = $grid.find('.rentalphoto-index--card');
    var $noResults = $('#rentalphoto-no-results')

    $searchInput.on('input', function () {
        var searchTerm = $(this).val().toLowerCase();
        var matches = 0;

        $cards.each(function () {
            var text = $(this).data('search').toString();
            var isMatch = text.indexOf(searchTerm) !== -1;

            $(this).toggle(isMatch);
            if (isMatch) {
                matches++;
            }
        });

        $grid.toggle(matches > 0);
        $noResults.toggle(matches == 0);
    });
});
```

I also considered a server-side version, with a GET form and a LINQ `Where(... Contains ...)` filter in the controller. I chose jQuery because it filters instantly and the list is small. The server version would scale better to a large database.

![Searching rental photos](images/rentalphoto-search.gif)

### RentalRequest Model and CRUD Pages

A `RentalRequest` records who wants to rent something, when, and for what project. I created the entity with display names and a required contact person, added its `DbSet` and migration, and scaffolded the controller and CRUD pages.

The scaffolded date fields were plain text boxes. I changed them to `datetime-local` inputs, which give the user a date and time picker.

```cshtml
@Html.TextBoxFor(model => model.StartTime, "{0:yyyy-MM-ddTHH:mm}",
    new { @class = "form-control", type = "datetime-local" })
```

### Rental Model with Inheritance

A rental is either a piece of equipment or a room. Both share a name, a cost and a list of flaws, but each has its own extra fields. I built a `Rental` base class with two child classes:

```csharp
public class RentalEquipment : Rental
{
    public bool ChokingHazard { get; set; }
    public bool SuffocationHazard { get; set; }
    public int PurchasePrice { get; set; }

    public override string RentalType
    {
        get { return "Equipment"; }
    }
}
```

Entity Framework stores all of them in one `Rentals` table (Table-Per-Hierarchy) and uses a `Discriminator` column to remember which class each row belongs to.

The story asked for one controller and one set of pages for both types. The Create action builds the right class from the chosen type, and a list of allowed fields protects against overposting:

```csharp
if (rentalType == "Equipment")
{
    var equipment = new RentalEquipment();
    TryUpdateModel(equipment, EquipmentFields);
    rental = equipment;
}
else if (rentalType == "Room")
{
    var room = new RentalRoom();
    TryUpdateModel(room, RoomFields);
    rental = room;
}
```

The fields for each type live in partial views, so the form pages share one pair and the display pages share another. On the Create page, jQuery shows only the fields for the selected type.

```javascript
function showTypeFields() {
    var type = $type.val();
    $equipment.toggle(type === 'Equipment');
    $room.toggle(type === 'Room');
}

showTypeFields();                    //on page load
$type.on('change', showTypeFields);  //when user picks a type
```

![Create Rental form switching between Equipment and Room fields](images/rental-create-type-switch.gif)

### RentalRequest Constructor and Time Methods

I added a constructor that records when the request was made, and methods that calculate how long the rental lasts and how much time is left.

```csharp
public RentalRequest()
{
    RequestedTime = DateTime.Now;
    Rentals = new List<Rental>();
}

public TimeSpan GetRentalDuration()
{
    return EndTime - StartTime;
}

public TimeSpan GetTimeRemaining()
{
    return EndTime - DateTime.Now;
}
```

The constructor had a side effect. MVC also calls it when it builds a model from a submitted form, so the scaffolded Edit action would have reset `RequestedTime` on every save. I changed Edit to load the existing record and update only the fields the user is allowed to change:

```csharp
RentalRequest rentalRequest = db.RentalRequests.Find(id);

string[] editableFields = { "ContactPerson", "Company", "StartTime", "EndTime",
                            "ProjectInfo", "RentalCode", "Accepted", "ContractSigned" };

if (TryUpdateModel(rentalRequest, editableFields))
{
    db.SaveChanges();
}
```

### Linking Rentals to Requests

One request can include many rentals, and a rental can belong to one request or none. I added a nullable foreign key to `Rental` and a list of rentals to `RentalRequest`.

```csharp
// Rental.cs
public int? RentalRequestId { get; set; }                  // null = not on a request
public virtual RentalRequest RentalRequest { get; set; }

// RentalRequest.cs
public virtual List<Rental> Rentals { get; set; }
```

The Create and Edit pages have a multi-select that only offers rentals that are still free, plus the ones already on the request being edited. The controller checks this again when saving, in case a rental was taken in the meantime.

```csharp
var available = db.Rentals
    .Where(r => r.RentalRequestId == null || r.RentalRequestId == rentalRequestId)
    .ToList()
    .Select(r => new { r.RentalId, Text = r.RentalName + " (" + r.RentalType + ")" });

ViewBag.RentalOptions = new MultiSelectList(available, "RentalId", "Text", selectedIds);
```

Deleting a request must not delete its rentals, so they are unlinked first:

```csharp
rentalRequest.Rentals.Clear();          // sets each rental's RentalRequestId to NULL
db.RentalRequests.Remove(rentalRequest);
db.SaveChanges();
```

Rentals that are already on a request are greyed out on the Rentals page. The Details and Delete pages of each model show the records they are linked to.

![Choosing several rentals on the Edit Rental Request page](images/rentalrequest-multiselect.png)

### RentalRequest Index Accordion

I replaced the scaffolded table with a Bootstrap accordion. Each bar shows the company, the contact person and the time left, the time until the rental starts, or "Rental ended". Clicking a bar opens a panel with the full details, and only one panel can be open at a time.

```cshtml
@if (DateTime.Now < item.StartTime)
{
    <text>Starts in @ShowTimeSpan(item.GetTimeUntilStart())</text>
}
else if (DateTime.Now < item.EndTime)
{
    <text>@ShowTimeSpan(item.GetTimeRemaining()) left</text>
}
else
{
    <text>Rental ended</text>
}
```

`ShowTimeSpan` is a small Razor helper that writes the time as days, hours and minutes, with the correct singular or plural.

![Opening and closing rental request panels](images/rentalrequest-accordion.gif)

### Request Sorting and Expired Toggle

Requests are sorted in the controller with the earliest start date first. `Include` loads each request's rentals in the same query, instead of running an extra query per request.

```csharp
var rentalRequests = db.RentalRequests
    .Include(r => r.Rentals)
    .OrderBy(r => r.StartTime)
    .ToList();
```

A request expires one week after its end time. Expired requests are hidden when the page loads, and a button switches between the current and expired lists without reloading.

```javascript
$items.each(function () {
    var isExpired = $(this).data('expired') === true;
    var show = (isExpired === showingExpired);

    $(this).toggleClass('d-none', !show);
    if (show) {
        shown++;
    }
});
```

jQuery's `.show()` can't override Bootstrap's `d-none` class, because `d-none` uses `!important`. Adding and removing the class itself solved that. Each list also has its own message for when it's empty.

![Switching between current and expired requests](images/rentalrequest-expired-toggle.gif)

### Survey Prompt

On the last day of a rental, its bar shows a "Take Survey" button and an "Ignore Survey" link. My first idea was to put everything in one model method, but the app has to remember the user's choice. I split the work instead: a stored `IgnoreSurveyPrompt` property, a model method that decides whether to show the prompt, and a controller action that saves the choice.

```csharp
public bool ShowSurveyPrompt()
{
    return !IgnoreSurveyPrompt && DateTime.Today == EndTime.Date;
}
```

The method compares dates only. `DateTime.Now == EndTime` would almost never be true, because it compares down to a fraction of a second.

"Ignore Survey" looks like a link but submits a small form, because it changes data and should be a POST request with an anti-forgery token. If nobody has answered a week after the rental ends, the Index action turns the prompt off automatically. The Survey model belongs to a later story, so the "Take Survey" button is a placeholder for now.

![Survey prompt on the last day of a rental](images/rentalrequest-survey-prompt.png)

### Rental and RentalRequest Page Styling

I styled the new pages to match RentalHistory and RentalPhoto. Most of it reuses classes I had already written for the form cards, details cards, buttons and menus, so only a few new rules were needed.

The Rentals page became a responsive card grid, with a dark tag for equipment and a gold one for rooms.

![Rentals page with equipment, room and reserved cards](images/rental-index.png)

![Rental Request details page](images/rentalrequest-details.png)


## Key Learning and Challenges

- **Entity Framework**
  - How code-first models, `DbSet`s and migrations turn into real tables, and how to check the result in SQL Server Object Explorer.
  - How EF's change tracking works, and why attaching a second object with the same key fails.
  - How inheritance maps to one table with a `Discriminator` column.
  - How to build an optional one-to-many relationship, and unlink records before deleting the parent.
- **MVC request flow**
  - Model binding by name, `Bind` lists to prevent overposting, and `ModelState` for validation.
  - Why delete must happen on a POST, and how route values like `/Details/4` reach an action.
  - Why the model binder also runs the constructor, and how `TryUpdateModel` with a list of fields protects values that shouldn't change.
- **CSS**
  - Specificity, and scoping styles to my own classes instead of overriding Bootstrap.
  - Flexbox truncation with `min-width: 0`, CSS grid with `auto-fill`, and positioning overlays.
- **jQuery**
  - Using `data-` attributes to pass server data to scripts.
  - Sorting DOM elements, and guarding area scripts that load on every page.
- **Git and Azure DevOps**
  - One branch per story and reviewing diffs before committing.
  - Recovering when I committed to the wrong branch.
  - Working around an unreliable network connection when pushing.
- **Debugging the environment**
  - Reinstalling and restarting SQL Server LocalDB.
  - Fixing an EF package version mismatch, and reloading the EF tools in Package Manager Console.
- **Design decisions**
  - Splitting logic between the model (rules), the controller (saving) and the view (display).
