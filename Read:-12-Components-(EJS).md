## EJS Partials
- Partials come in handy when the same HTML occurs in multiple views
  - If this HTML needs to be changed, you don't have to go to every instance and change the HTML - can just declare this HTML through a partial, then change the partial as needed to modify it in every place it occurs
- Under views/partials/directory, create a file with appropriate file name which contains only HTML for that stuff
- Can now use these partials in .ejs template files
- Any JS or non-HTML syntax you include in templates always surrounded by <% %> delimiters
- Include partial in EJS with <%-partialfilename%>, file name relative to template location
- Creating and including partials are very straightforward with EJS