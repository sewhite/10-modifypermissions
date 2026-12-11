Project user roles extension version 0.2 

NOT AN OFFICIAL PARATEXT 10 EXTENSION

# project-user-roles

Currently Paratext 10 Partner release enforces the user permissions in the project that can be modified in the registry and in the Paratext 9 User Permissions dialog. But Paratext 10 does not show what those permissions are. I trust this will be in place in future versions of Paratext 10, but in the meantime I made this extension (coded by Claude) to make them visible and allow project administrators to make some modifications. 

Major changes like adding or removing users, or modifying a user's role need to be done in the registry, because those changes need to sent directly to the registry, not just changed in the project user access file. The plugin does show a link to the project registration. (Currently if you change those in Paratext 9, these changes go directly to the registry. You may have noticed that Paratext 9 will not let you make permission changes if you do not have an Internet connection. Just changing the permissions file in the project is not sufficient, as Paratext 9 will say your copy of the permissions is not current and show the current registry permissions).

Install this extension by downloading the zip file from the release folder, and copying it to Paratext 10's installed extensions folder. (Currently \C:\Users\_username_\.paratext-10-studio\installed-extensions -- don't overlook the period or full stop at the beginning of the paratext 10 studio folder name) 

Open it from a project's **Project** menu (_Project User Roles..._) or pick a project from the
dropdown.
<img width="481" height="435" alt="image" src="https://github.com/user-attachments/assets/f97a1501-4d41-46c7-bd69-feb0a4c9c6f9" />
 
 Everyone can view the project's users, roles, book access and permissions. If the
Paratext user registered on this computer is the project's **Administrator**, book access and
the five "Other" permissions become editable. (Terms list, Renderings, Spellings, Parallel Passages, Progress). Changes do not take effect until you click the Save button at the bottom of the permissions display. Also at the bottom is a link to the project registration page, where you can add or remove users, or change a user's role. 
Screenshot of the extension (user is an administrator of the project)
<img width="1785" height="841" alt="image" src="https://github.com/user-attachments/assets/ad923521-e7d7-4197-8220-f15be00a690f" />



## Template Info

This extension is built from a Webpack project template pre-configured to build a Platform.Bible extension. It includes only the bare essentials required for an extension to work. The template is at https://github.com/paranext/paranext-extension-template

