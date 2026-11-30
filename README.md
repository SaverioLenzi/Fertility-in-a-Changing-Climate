# Editing the project website

The files are ready for GitHub Pages. Upload the files and folders from this ZIP to the root of your project repository.

| To change | Edit |
| --- | --- |
| Homepage text and invitation | index.html |
| Application instructions | call.html |
| Bios, affiliations, or personal links | team.html |
| Project schedule | timeline.html |
| Colors, paragraph alignment, or portrait size | style.css |
| The downloadable call | Call-for-Research-Coauthors.pdf |

On GitHub, open the file, click the pencil icon, edit the words between the HTML tags, then choose **Commit changes**. If GitHub Pages is enabled from that branch, the change will redeploy automatically. Open the published website to check it.

For example, change the text between the opening and closing heading tags in `<h2>Be part of this research!</h2>`. In a link, edit the address inside `href="..."` to change the destination and edit the text between the tags to change what readers see.

## Replacing the call PDF

Open the editable Word call, make your changes, and save a copy as **Call-for-Research-Coauthors.pdf**. On GitHub, use **Add file → Upload files** at the repository root and upload the PDF with that exact filename, then commit. Update the corresponding wording in **call.html** if it changed.

## Adding the supplied headshots

Save the original attached photos as **marion.png** and **save.png**. Place them in an **assets** folder at the repository root. The Research Team page already points to these files and crops them into circles. Until the files are present, the circles display initials.

## Funder logo

The footer uses a combined STEG and CEPR logo hosted by CEPR. To host it with the site, save the image as **assets/steg-cepr.png** and change the logo image's `src` in **index.html**, **call.html** and **team.html** to `assets/steg-cepr.png`.

