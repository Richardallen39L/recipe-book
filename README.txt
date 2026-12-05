Recipe Book v4.0.0 (web, Google Drive)
Upload the files in this folder to your GitHub Pages repo (replace the old ones).

New in 4.0.0
- Baseline release. No functional changes from 3.36.3: this is the full, consolidated build, re-baselined at version 4.0.0 (app header, service worker cache name and this README). Everything in 3.x below is included.

New in 3.36.3
- A saved make can now have its Curing plan set or changed on its own page (Sausages section: weigh-in days, turn days, ready day, with Save plan and Use the recipe's plan). Before this the plan was copied into the make when it was saved and could not be changed afterwards, so a make saved while the recipe's plan was empty had no dates and the Add to Google Calendar button never appeared. Once the plan has dates the button appears and puts them in the calendar "Cheese and Salami". The editor is hidden once events are in the calendar (Remove from calendar first to change the plan).

New in 3.36.2
- The converter now recognises gal, gals, qt, qts, ltr and ltrs as well as the full words (a recipe in your Sausage tab uses "gal"). Settings > Conversions says that pints, quarts and gallons use UK sizes and that American recipes need the volume rows changed.

New in 3.36.1
- A recipe in Other recipes is now converted to grams and millilitres whenever you save it, whether you typed it, imported it or edited it (the tick box in Settings > Conversions, on by default, turns this off). The original amounts go in the ingredient notes ("was 1 1/2 cups"), and the Saved message says how many amounts were converted. A recipe saved earlier in cups and spoons is converted the next time you save it, or all at once with the Convert all button.

New in 3.36.0
- Settings has a Conversions tab (the old Measures tab). Solids go in grams and liquids in millilitres (litres from 1000 ml). Ounces, pounds, kilograms, cups, spoons, dessertspoons, pints, quarts, gallons, fl oz, cl, dl and sticks of butter are converted, and the original amount is added to the ingredient's note ("was 1 1/2 cups"). Amounts with no unit (4 carrots), and tins, cloves, bunches and the like, are left alone. A stick of cinnamon or celery is not touched; a stick of butter is 113 g.
- "Convert all recipes in Other recipes..." shows what will change (recipe, ingredient, old amount, new amount) before anything is saved, and each recipe is saved with a History version so it can be restored. Only the Other recipes tab is converted.
- A recipe imported into Other recipes is converted automatically (switch it off with the tick box), and the import screen says how many amounts were converted.
- The tables are all editable: weights (grams in one unit; your table is the starting point and the rows you already had are kept), volumes (ml in one unit), and a new table of cups, spoons and sticks of particular ingredients (a cup of flour is 125 g, a cup of sugar 200 g, a cup of butter 227 g...) with the general figures used for anything without a row. A list of words decides what is a liquid. Converted amounts are rounded to tidy figures (switch off in the same tab). Cups or spoons that had to use the general figure are marked with an approximately-equals sign in the preview.

New in 3.35.0
- Photos: you can now draw SEVERAL boxes ("Which parts of the photo?"), for example one round the ingredients and one round the method, leaving out the introduction and pictures. They are read in the order drawn, each straightened on its own, which matters because the lines in different parts of a curved book page slope differently. Undo last box and Clear boxes are there too. On a test page this took the method from half-lost to every sentence read.
- Lines the reader cannot trust (very low confidence, or mostly words it does not recognise) are no longer passed on as nonsense: they become [unclear in the photo]. In an introduction or notes they are left out (the warnings say how many); in the ingredients they become a highlighted line; in the method they stay in the step so you can type the missing words from the photo.
- Specks inside a line are trimmed, and 1% before teaspoon/tablespoon/cup is read as a half.
- A line starting "Serves 4" is no longer taken for the recipe name (the file name is used instead).
- A method step that stops mid-sentence is joined to the next paragraph; a method that is one or two long paragraphs is split into one step per sentence.
- An ingredient continued on the next line ("toasted" / "and torn into rough pieces") is kept as one ingredient, and a line starting with a cooking verb ends the ingredients even with no Method heading.

New in 3.34.2
- Import of recipes with no Ingredients or Method headings (a magazine or card photo): the ingredient lines are found by their amounts, lines with no amount between them (freshly ground black pepper, Parmesan cheese to serve) stay in the ingredients, and a brand name that wraps onto a second line (190g jar Green Giant / White Asparagus) is kept as one ingredient. "Serves 2" is no longer mistaken for a group heading, which had turned the recipe into a several-part recipe and lost the method.
- A title in capitals over two lines (PASTA WITH ASPARAGUS / AND PARMA HAM) becomes one name in title case.
- A method that is one long paragraph is split into one step per sentence.
- Photos: stray marks and specks picked up from pictures beside the text (an illustration next to the recipe) are trimmed from the ends of lines.

New in 3.34.1
- Import draft screen: a Copy details button copies the text the import worked from, the crop and angle used for a photo, the warnings and the draft as it is now (name, ingredients, method, notes) as plain text, to paste into a chat instead of taking screenshots.

New in 3.34.0
- Photos now open a "Which part of the photo?" box first. The page is straightened automatically (a Straighten slider and Turn left / Turn right buttons fix the rest) and you drag a box round ONE recipe or ONE column. Two-column book pages used to be read straight across both columns and came out as garbage; read one column at a time they come out in the right order.
- The picture is evened out for shadows and uneven light, and read as one column of text so that table rows (name ... 33 g 5.5 tsp) stay together.
- Import understands book-style recipes: amounts in two measures on one line (Salt 33 g 5.5 tsp: the grams are used, the spoons kept as a note; use scale kept as a note), the main meats listed above an "Ingredients per 1 kg of meat" heading (they go in the Meat group), a method that starts with no Method heading (Grind, Mix, Cut, Stuff...), and an inline "Notes: ..." line.
- Words split across lines (con- / tainer) are joined without the hyphen.
- The reader often drops a decimal point (2.5 g read as 25 g). Amounts it was unsure of are highlighted; check them all against the book.

New in 3.33.0
- Import from file now reads photos: drop or choose a .jpg, .png, .webp or .bmp picture of a recipe (or press Photo... on a phone to take one). The text is read on your own device with Tesseract, then goes through the same draft screen as any other file. The first use downloads the reader (about 3 MB plus its engine) from the internet; later uses are mostly cached.
- Scanned PDFs (pages that are pictures, with no text) are read the same way instead of being refused; the first 6 pages are used.
- A photo taken sideways or upside down is turned and re-read automatically when the first read is poor.
- Amounts the reader was unsure of (typically a misread half or quarter sign) are highlighted with the usual warning, and the draft says how sure the reader was overall. Show the original text now also shows the photo beside the recognised text.
- Keep a copy of the file in Drive works for photos too.

New in 3.32.0
- Import from file is better at names: a recipe file that starts with "Ingredients" (or any heading) no longer takes its first ingredient as the recipe name. If the text has no title line, the recipe is named from the file name (underscores and dashes become spaces; trailing version or copy markers such as v2, (1), copy, final are dropped; generic names such as Document1 or download are ignored). A title line in the text still wins when there is one. A note on the import screen says when the name came from the file name.
- "2 x 400g tins tomatoes" is now read as 800 g tomatoes (the note keeps "2 x 400 g tins").

New in 3.31.1
- Past dates are now sent to Google Calendar as well, so a make recorded after the fact can be caught up with all its weigh-in and ready dates.

New in 3.31.0
- Edit screen: all fields use one font size; Favourite and Has a curing / drying period are larger tick boxes in a coloured band; the Curing plan is a separate coloured panel with its own title (cured %, weigh-in days, ready day). The explanatory text and the Turn days field are gone (no turn dates for sausages).
- Past make... button beside Start Make: record a make you did earlier (pick the date), add sausages and weights, save it, and the weigh-in and ready dates count from that date.
- The Log a turn button is removed from the saved make page.

New in 3.30.1
- Ticking Method step 1 during a make warns if any ingredient (Step 0, mise en place) is still unticked, naming them; you can tick the step anyway or go back.

New in 3.30.0
- Sausages made: during a make of a recipe with a curing period, a Sausages made card sits under the Method. Add sausages (labels A to Z, date added automatically), type each initial weight and see its target (the recipe's cured %, 70 by default) straight away, with a note per sausage.
- A saved make now opens as the same recipe page (pink background, Saved make bar) instead of an HTML file: press Open under Curing now or Earlier makes in the Make log. Ticks and times are kept and editable, the Make notes can be edited, and each sausage has an Add weigh-in row (date and weight). After every weigh-in the app shows the weight, % of initial and an estimated end-of-cure date, using the weight lost so far (the last two weigh-ins once they are at least 2 days apart, as drying slows down). The summary line gives the latest estimated end of curing.
- Turns, Finish curing and the Google Calendar buttons moved into this page. Back to the recipe returns to the normal page. The HTML report is still there as a download.
- Older saved makes open the same way.

New in 3.29.0
- Optional Curing plan in the recipe editor (shown when the recipe has a curing period): weigh-in days, turn days and a ready day, counted from the day of the make (e.g. 7, 14, 21 / 1-7, 8-28/2 / 42; a w means weeks).
- Under Curing now, Add to Google Calendar puts those dates in your calendar "Cheese and Salami" as all-day events; Remove from calendar takes them out; Finish curing removes the ones still to come. The first time, Google asks you to allow Calendar access (needs the Calendar API and the calendar.events and calendar.calendarlist.readonly scopes in the Google Cloud project, done).
- The plan is copied into each make when it is saved, so later edits to the recipe do not move that make's dates.

New in 3.28.0
- Step 0 (Mise en place) no longer repeats the ingredients: when a make starts it is a card between Make this recipe and Ingredients, with a count of ingredients ticked in the Ingredients table.
- The Make in progress bar has a heavy underline and a stronger shadow.
- Curing weights: on a recipe marked as having a curing period, Save this make has a Sausages section (labels A, B, C..., initial weight, note). Each sausage's target is the recipe's cured % (70 by default) of its initial weight. The saved make then appears under Curing now in the Make log, where you can record dated weigh-ins for every sausage, edit notes, log turns, and Finish curing. The report and the earlier-makes list show the weights and history. No schedule is needed.

New in 3.27.0
- Start Make and Cancel buttons just above the Make this recipe card.
- Every recipe now shows Step 0, Mise en place, at the top of the Method; once a make is started it carries a tick list of the (scaled) ingredients, kept in step with the Ingredients table, and records when everything was ready.
- Start Make warns if the recipe has no method steps apart from Step 0.

New in 3.26.1
- Fix for loading stalling part-way: every Drive read now times out after 25 s, retries on rate-limit/5xx errors with backoff, and a stuck sign-in popup gives up after 45 s. Recipes are fetched 4 at a time, the status shows 'Loading from Drive... (n of N)', the list refreshes as files arrive, and any file that cannot be read is named in the Drive status panel.

New in 3.26.0
- Total Weight is now the first large line at the top right, above Salt and Fat, and is no longer repeated in the Fat text (which now ends "total fat X g").
- The "N ingredient lines counted" text is gone. If an ingredient that matters to the salt or fat figure has no weight (meat, salt, or anything fatty or salty, for example "to taste" salt or an ingredient with no amount), a highlighted warning lists it under Total Weight.
- Cured Weight: tick "Has a curing / drying period" when editing a recipe. A "Cured Weight" line then appears under Total Weight, 70% of the total by default (the percentage can be changed per recipe). Existing recipes are not ticked; tick the ones that cure or dry.
- Sticky column headings are now highlighted (tinted band, bold dark text, coloured underline and a shadow) so they stand out when scrolling.
- Make log (all tabs): press Start a make in the Make log card. Every ingredient and method step gets a tick box (steps record the time ticked) and a bar at the top shows progress. Fill in result /10, actual weight made, observations, mistakes, improvements and notes, then press Save make. Saved makes sit under Earlier makes on the recipe, with a Report download, and a Lessons box shows past mistakes and improvements. A make in progress is saved to Drive after every tick, so it can be carried on from the other device. Files go in a new "makes" folder inside Recipe Book Data.
- Separate file: RecipeBook-vs-CheeseBook-comparison.txt (UI and function differences, and what to align if the two apps are merged).

In 3.25.1
- Fix: the unit box in the recipe editor (g, tsp, etc.) is now a proper dropdown listing every unit. Before, it was a typing box whose list only showed units matching what was already in it, so it appeared to do nothing. Choose Other… to type a unit that is not listed.

In 3.25.0
- Column titles stay visible while scrolling: every table heading now sticks to the top of whatever is scrolling (the page, or a scrolling box such as the Ingredient norms grid). The editor's ingredient table and the Measures grid now scroll inside their own box (up to about 70% of the screen height) so their headings can stay in view.
- New-recipe wizard: when you save a NEW recipe (typed or imported), a short wizard walks through each ingredient the app does not know. For an unknown ingredient it asks for the words in the name, salt %, fat %, weight of one item (required if the recipe counts it, such as 2 wombat steaks) and an optional note. It also asks for the weight of one item for known ingredients the recipe counts without a unit, and for the grams in a unit the Measures list does not know. Buttons: Next, Skip this one, Skip the rest (keeps what you have entered), and Back to the recipe (cancels the save). Nothing is saved to the norms until the end. Turn it off in Settings -> Organisation -> New recipes (per device). Existing recipes are not put through the wizard; use the + buttons and the Unrecognised tab for those.
- Ingredient norms have a Note column (for example where a figure came from). It is also filled in by the wizard.
- Fix: figures saved from the Unrecognised tab are no longer undone if you later press Save settings on the Salt & Fat tab (the Settings page is redrawn after each save).
- Checked figures (list version 6): egg 0.4 salt / 9.5 fat / 50 g each, egg yolk salt 0.12, butter salt 0.02. A saved row is updated only if it still has exactly the old figures, so rows you have edited are left alone. The suggested figures for beurre, puff pastry, œufs entiers and crème liquide match the checked values.

In 3.24.0
- Unrecognised tab, second card: Rows left at 0 salt and 0 fat. It lists Ingredient norms rows with both figures at 0, with the ones likely to be wrong first (for example butter, cream, eggs, nuts, French sel for salt, and any built-in row that has been zeroed, such as pork shoulder) with a suggested figure already filled in. Edit the figures and press Save, or press Really 0 to keep a row at 0 and stop listing it. The rest are under Probably fine.
- The add dialog (the + button) no longer turns a blank salt or fat into 0: both must be typed, 0 if there is none. Typing 0 and 0 on purpose marks the row as really 0.

In 3.23.0
- Unrecognised tab: the recipe names are now links. Click one to open that recipe in the editor (you can add the ingredient to the norms with the + button there, or rename the line). Save, or Cancel, returns you to the Unrecognised list, which has refreshed. Opening a recipe any other way, or switching tab, forgets the return. A long list of recipes is cut to five names with a "+n more" link that shows the rest.

In 3.22.0
- Settings has a new tab, Unrecognised, holding the Ingredients not in the list card (moved from Salt & Fat). The tab name shows how many ingredients are unrecognised, for example Unrecognised (4), and the count drops as you add them with the + button. This tab needs no Save settings button because each + saves straight away.

In 3.21.0
- Ingredients not in the list: a new card at the top of the page that holds the Ingredient norms (Settings), listing every ingredient in all your recipes that the Ingredient norms do not recognise, with how many recipes use it and a note where the name is genuinely ambiguous (fennel: seed or bulb; ginger: fresh or ground; cloves; garam masala; vanilla; horseradish; soy protein; plain pepper). Click + to add one with your own figures; the list refreshes. The add dialog shows the same note.

In 3.20.0
- Check source files: a linked file that is in the Bin or has gone now gets the same drop-down as the other problem items. It offers any live file in Drive with the same name, and Link this one switches the recipe or note to it.
- Staying signed in to Google Drive (tablet): Google only issues sign-ins that last about an hour, and a tablet browser blocks the small sign-in window unless you have just tapped. The app now (1) remembers which Google account you used, so no account chooser is shown, (2) renews the sign-in on your first tap once it has run out or is within 10 minutes of running out, which is when the browser allows the window, and (3) records each sign-in in the Drive status window (tap the sync indicator), with whether the sign-in and account are kept on this device. The app never uses GitHub: it is only hosted there.

In 3.19.0
- Spices and herbs added to the built-in Ingredient norms (list version 5): black and white pepper, paprika, cumin, cayenne, curry powder, turmeric, cinnamon, cardamom, nutmeg, mace, allspice, fennel seed, caraway, juniper, star anise, saffron, fenugreek, ground and fresh ginger, thyme, marjoram, oregano, sage, rosemary, bay leaf, basil, mint, dill, tarragon, chives, plus dextrose, brandy, barley, morel, casing, starter culture and bactoferm. Dried and fresh herbs have separate rows ("Dried thyme" uses dried figures, plain "Thyme" fresh ones). A list you have already saved keeps everything it has, including your own edits and rows, and simply gains any of these it does not already contain; nothing is overwritten. Still deliberately unrecognised because they are ambiguous: fennel (seed or bulb), ginger, cloves, garam masala, vanilla, horseradish. Use the + button to add them with your own figures.
- Lard stays typed as meat on the Sausage tab.

In 3.18.0
- Moving ingredients in the editor: clicking a line's up or down arrow now selects that line (it is highlighted) and shows a move bar that stays fixed at the top of the ingredient list: Moving <name> (line n of m), with Up, Down and Done buttons. Click Up or Down on the bar as many times as you like without moving the pointer; the line carries on moving and stays in view. Alt+Up / Alt+Down on the keyboard do the same. Done (or deleting the line) clears the selection.

In 3.17.0
- Unrecognised ingredients are flagged. An ingredient whose name is not found in Settings -> Ingredient norms (no salt, fat or each-weight row matches, and you have not typed your own salt or fat for the line) is shown with its name in quotes and a small + button in the recipe, and with a dashed name box, a + button and a note under the table in the editor and the import review. Click the + to add it to the Ingredient norms (words in the name, salt %, fat %, optional weight of one item); the flag then disappears everywhere. Until then its salt and fat count as 0. The flag does not print.
- Meat words: Settings -> Ingredient norms has a new Meat words box. On the Sausage & bacon tab an imported ingredient is typed as meat when its name contains a built-in meat word or one of the words you add there. The built-in list now also has sausage, kielbasa, chorizo, salami, pancetta, lardons and prosciutto.

In 3.16.0
- Back and forward buttons (arrows at the top left of the header): step back and forward through the recipes and notes you have looked at, across tabs too. Also Alt+Left / Alt+Right on the keyboard and the back / forward buttons on a mouse. From Settings, Search and so on, Back returns to the last recipe. If you have unsaved edits you are asked before leaving.
- Import fixes (found with the Polish Rejbak recipe, which lost all its meat lines): an ingredient line with no amount, such as "Salt and plenty of freshly ground black pepper", no longer ends the ingredient list while more ingredients follow; sub-headings such as "Potato mixture" and "To grease and serve" are read as groups; amounts like "750g-1kg" are read as a range (the midpoint is used, as for other ranges); PDF page headers such as "Polish Rejbak - 1" no longer become the recipe name; and long one-line method paragraphs are split into separate steps.

In 3.15.0
- Pork substitute: on a Sausage & bacon recipe with a pork shoulder or belly line, Make this recipe has a "Pork substitute (loin + back fat)" tickbox. Ticked, the shoulder / belly lines show 0 and the pork loin line is added (or increased, if the recipe already has a pork loin / lean pork line) and the back fat line is added or increased, keeping the same total weight and the same fat (loin and back fat fat% come from Settings -> Ingredient norms). The loin line becomes the "By ingredient" reference, so type the weight of loin you have and everything else scales to it. Salt, fat and % of meat all follow the swapped amounts. Ticking or un-ticking keeps the batch at the same multiple of the recipe. The saved recipe is never changed unless you press Use as the recipe (it then replaces the shoulder / belly lines with the loin and back fat shown).
- This replaces the "Using loin and back fat instead" card and the "Total loin" scaling choice from 3.14.0.

In 3.14.0
- Text size: Settings -> Organisation -> Text size (Normal, Large, Larger, Largest). It scales the text everywhere in the app and is kept per device, so the tablet and the PC can differ. The default is now Large (a little bigger than before). Printing always uses the normal size.
- "Using loin and back fat instead": the card now always ends with a Total loin to buy line (with the total back fat to add), and "Total loin (if using loin and back fat instead)" is a new choice in Make this recipe -> By ingredient. Type the weight of loin you have and the whole recipe scales to use exactly that much loin.

In 3.13.0
- Filter dropdown: under the filter box the list now holds All, Favourites, the salt option and every category of the current tab (with the number of recipes in each). On the Notes tab it holds All and the note kinds.
- The filter text and dropdown are cleared when you swap tabs.
- Catalogue: the app keeps two spreadsheet-style lists in Recipe Book Data. catalogue.csv has one row per recipe and note (tab, category, favourite, source file ID, file name, link) and is updated a few seconds after each save. originals.csv lists every file in the files folder with its folder and which recipes use it (files nothing uses show a count of 0); it is updated by Check source files and by Settings -> Drive & data -> Update catalogue now.
- Check source files is now quiet and quick: files linked by ID are confirmed from one listing of the files folder instead of one Drive call each, and the report shows only what needs a decision. One button links every found-by-name file by ID; recipes found in several places or with a possible match get a drop-down to choose the file and a Link this one button. Recipes with no source file are tucked under their own heading, and the full list is under Show all.

In 3.12.0
- Linked files are now also matched approximately inside Recipe Book Data / files: if no file has the same name (ignoring case, punctuation and extension), a single file whose name shares most of its words (for example an extra "v2" or "copy") is used. Open file uses it; Check source files lists it as "Possible match (please check)" with the file it found, and "Link N possible matches by ID" fixes them after you have looked at the list.

In 3.11.1
- Settings -> Drive & data -> "Show what the app sees in Recipe Book Data": lists the Recipe Book Data / files folders and every file the app can see, with a search box and a Copy list button. Use it to find out why a linked file is not found.
- Check source files shows the app version, and for a file that is not found it lists the closest names in Recipe Book Data and any error from the folder search.

In 3.11.0
- Open file and Check source files now look first in Drive -> Recipe Book Data -> files and all its sub-folders for a linked file given by name or path. Names are compared ignoring case, punctuation and the file extension, so "1001 Sausage Recipes - Index.xlsx" finds "10-01 Sausage Recipes - Index.xlsx"; when several files match, the one whose folder matches the folder in the stored path wins. If nothing is found there, the whole Drive is searched as before.
- "Make N name-based links permanent" now also covers files linked from notes.

In 3.10.1
- Open file no longer trusts an old remembered link: it checks the remembered file still exists (not deleted or in the Trash) and otherwise searches Drive again, preferring the newest copy. This fixes links that stopped working after files were moved or re-uploaded.
- Check source files now also lists the files linked from the Notes tab.

In 3.10.0
- Ingredient flags: ingredients that are typical of ultra-processed food (cutter phosphate / Kutterhilfsmittel, flavour enhancers such as MSG and yeast extract, glucose syrup / maltodextrin / dextrose, carrageenan, xanthan and other texture additives, protein isolates, emulsifiers, colours and smoke flavour, preservatives, ready-made seasoning blends) get a flag next to the ingredient, in the recipe editor as you type, and an "Additives" line at the top of the recipe. Click it for the list with the share of the mix, why it is flagged and a workaround. Curing salt / nitrite is shown but not counted (safety ingredient, no substitute).
- Settings -> Ingredient flags: edit the words (any language), the notes, switch rows off or add your own.

In 3.9.0
- Check source files: "Found by name" is treated as fine (listed after the real problems); making it permanent by ID is optional. "Tick all with no source file in [tab]" lets you pick one tab (for example the Sausage tab) and give all its blank recipes the Sausage Calculator workbook as their source in one go.

In 3.8.0
- Check source files: a Tab column, tick boxes on recipes without a working source file, and "Use this file for the ticked recipes" - type a file name (for example Sausage_Calculator_v30.xlsm) and every ticked recipe gets that file as its source. For recipes that only exist in a workbook.

In 3.7.0
- Settings -> Check source files: lists every recipe as linked by ID, found by name, found in several places, not found, linked file gone/in the Trash, or no source file, with the Drive folder each file is in. Copy report puts the list on the clipboard. "Link N found files by ID" turns name-based sources into ID links (they then survive renaming or moving the file). Needs "Allow access to my Drive files" once.

In 3.6.0
- Every recipe now shows a Source file card, even when it has none ("No source file yet" with an Attach file button). Attach file copies the file into Drive (Recipe Book Data/files) and links it by ID, so it still opens if the file is renamed or moved. The editor has Attach file and Clear buttons beside the Source file box.

In 3.5.0
- Ingredient norms: fat % for pork loin 17.4, pork shoulder 24.3, pork belly 26.8 and back fat 100 (also "belly pork", "backfat", "fat back"). Settings you saved earlier are kept; only these rows are updated.
- A recipe with pork shoulder or belly now shows a card "Using loin and back fat instead": the loin and back fat weights that give the same total weight and the same fat as the cut in the recipe. It follows the scaling.

In 3.4.0
- The detailed Salt analysis, Salt & cure check and Fat analysis no longer sit under the ingredients. Click the Salt % or Fat % figure at the top of a recipe to open the detail in a pop-up (Esc or Close to dismiss).
- Import from file now reads recipes made of several parts (a heading, its ingredients, then its method, repeated): each part's ingredients are grouped under the heading and its method goes into the Method under the same heading. French or other languages are kept as written. "Ou 100 g ..." lines become a note on the ingredient above.

In 3.3.0
- Duplicate now numbers itself if "(copy)" already exists: Name (copy), Name (copy 2), and so on, so saving no longer fails on a name clash.

In 3.2.0
- The ☰ button at the top left shows or hides the recipe list so the recipe gets the full width. The choice is remembered on each device.

In 3.1.2
- Quit button restored (top right). It waits for pending Drive saves, then closes the window.
- Fixed the install clash with Cheese Book: the app manifest now has its own unique id (recipe-book).

In 3.1.1
- The version number (e.g. v3.1.1) is shown in the app header and in the window title.
- The service worker now bypasses the browser cache so an installed copy picks up new versions at the next open.
- New maskable icon (icon-maskable-512.png) so Android does not crop the app icon.

In 3.1.0
- Click any column heading in a list to sort: 1st click A-Z (or low-high), 2nd Z-A, 3rd back to the original order.
  Works in the recipe amounts, salt and fat analysis, reports, salt ranges, Ingredient norms, Units and Conversions.
  (Tabs, Categories and the recipe editor are not sortable because their order is something you set.)
- Settings has sub-tabs: Organisation (Tabs, Categories), Salt & Fat (Targets, Norms), Measures (Units, Conversions),
  Drive & data. Save settings applies to Salt & Fat and Measures.

Setup, Drive and Open-file notes are unchanged from 3.0.0:
Open file needs the drive.readonly scope added under Google Cloud -> OAuth consent screen -> Data access.
