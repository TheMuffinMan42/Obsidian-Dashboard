# Obsidian-Dashboard

Based on Dashboard-Komorebi by InlitX https://github.com/InlitX/Obsidian-Dashboard-Gallery/tree/main

![Dashboard screenshot](example_dashboard.png)

I modified the original dashboard, removing what I personally didn't need. A To-Do list and a search bar have been added so you can search your vault for notes through the dashboard.

## Required Plugins

To use this dashboard you will need the following plugins:
- Dataview
- Quickadd (optional)

## How to install & use

1. Download Dataview plugin, and enable javascript queries in the settings.
2. Copy `Dashboard.css` into `<your vault>/.obsidian/snippets/`.
3. Enable the snippet in *Settings → Appearance → CSS snippets*.
4. Add the property `cssclasses: dashboard-layout` to the frontmatter of the note you'd like as your dashboard.
5. Copy the contents of `Dashboard.md` into the same note.
6. Enjoy!

For the weather API, you can download a free API key at https://openweathermap.org/. It might take about half an hour before it starts working.

To change colours and such to match your own themes, simply modify the css file by changing the values of the hex colours at the start of the file.

If you'd like to add your own quotes to the quotes list, simply add them to the javascript within dashboard.md. A random one will be picked from the list each time the dashboard is opened.

The title of the dashboard and subtext is also editible from reading view. Click on the title to type your own!

## Additional Info

For the banner, I use Banners Reloaded by dgcreations00 https://github.com/dgcreations00/obsidian-banners-reloaded. If you use this plugin, you can change `Content start margin` in its settings to move the quotes to overlay over the banner itself, which is how I've got it set up.

Turning off `Readable line length` in Obsidian Settings → Editor makes it so that there is no difference in the dashboard between edit and reading view, but it affects your whole vault. Turn it on or off depending on your preference.

