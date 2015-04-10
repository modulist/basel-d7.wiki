Basel is a theming framework that was originally built for Drupal 8. It's been backported to Drupal 7, and this repository contains only the code for the earlier version.

### Origins
In part, Basel is a rewrite of Bootstrap, and makes extensive use of Bootstrap's grid classes and form elements. 

The grid system is based on singularitygs, which has flexible columns based on percentages. Singularity's breakpoints make for easy support of responsive theming.

### Organization
Basel has a vanilla parent theme and a sample child theme in the 0.9.1 release. The parent or core theme contains the foundation styles in **/basel/sass/base/**. These are standalone styles without dependencies outside that folder.

The child theme builds on the foundation styles in **basel/sass/base**. In fact, there is no child_theme/sass/base folder. However the other folder follow SMACSS naming conventions:

`/sass`
  `/abstractions`
  `/components`
  `/layouts`
  `/ui`
  `/layouts`

The child_theme also has a **/~disabled** folder where you can move code to disable it without deleting it. Hopefully, you'll find it as useful as I did building the theme.
