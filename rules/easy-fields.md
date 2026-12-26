---
trigger: glob
globs: "**/blocks/*/block.php, **/blocks/*/render.php, **/fields/*/*/field.php"
description: "How files of Easy Fields blocks and post fields are changed safely in a WordPress theme or plugin."
---

# Easy Fields files

This holds only for a file of Easy Fields: a `block.php` with `easy_fields`, the `render.php` beside it, or a `field.php` in `fields/<post-type>/<field>/` of a project that uses Easy Fields. Leave other blocks alone, such as those of ACF.

- Read the skill `easy-fields-blocks` before you add, rename, retype or remove a field. A changed name or type can delete saved values the next time someone saves the post.
- Read values with `easy_fields_get( '<field>', $block )` and escape each one where you print it: `esc_html()` for text, `esc_attr()` in attributes, `esc_url()` in `href`. Only what you read with `array( 'html' => true )` is ready to print.
- The block has to work when every field is empty.
- Use only field types and options that the skill names. Do not guess.
- When you are done, run the check in the skill `easy-fields-blocks`, under "Check before you are done".
