# Easy Fields for Antigravity

Describe the block or the website you want. Antigravity builds it in WordPress with [Easy Fields](https://www.unleash-wp.com/en/plugins/easy-fields/), and you can change every text and picture later in the editor, without AI and without code.

This plugin for Antigravity is free, and so is Easy Fields.

## What is in it

| Part | What it does |
|---|---|
| Skill `easy-fields-blocks` | Blocks, post fields and options pages in PHP, with the right field types and safe output |
| Skill `easy-fields-website` | A whole website as drafts, from your description or a starter theme |
| Rule `easy-fields` | Joins in when you work on the files of an Easy Fields block, so saved content stays safe |

All of it is text. The plugin contains no MCP server, no hooks and no scripts. [Read what it does](docs/privacy.md).

## Before you start

You need a test site with WordPress 7.2 or newer, PHP 8.1 or newer and the plugin Easy Fields. Our [quick start](https://support.unleash-wp.com/en/guides/easy-fields/ai-quick-start) leads you through it.

- **For single blocks** you only open the folder of your theme or plugin in Antigravity.
- **For a whole website** Antigravity also needs a connection to your site. The quick start explains it. Put the connection into your own settings, `~/.gemini/config/mcp_config.json`, and not into the project, because it can hold a password.

## Try one of these

```text
Make a team section with Easy Fields: photo, name, role and a link for each person.
```

```text
Add an image and a link to my existing block. Do not rebuild it, and keep what is in my posts.
```

```text
Build a website for my coffee bar with Easy Fields. Dark, warm, big photos, bold headlines.
Pages: home, menu with prices, about us, contact with opening hours.
I want to change every text, price and picture myself later. Show me your plan first.
```

## What you get

AI often puts your texts straight into the code. Then you need AI again for every small change.

With Easy Fields you get normal WordPress blocks with fields for text, images, links, dates and colors. A new block is a folder with `block.php`, `render.php` and `style.css`. It needs no JavaScript and no build step.

```php
<?php
return array(
	'name'        => 'acme/card',
	'title'       => 'Card',
	'edit_mode'   => 'panel',
	'easy_fields' => array(
		'photo' => array( 'type' => 'image', 'label' => 'Photo' ),
		'title' => array( 'type' => 'string', 'label' => 'Title' ),
	),
);
```

WordPress itself stores your content, in the post or in its own tables. Before you switch Easy Fields off, ask Antigravity what that means for your blocks.

## Good to know

- Work on a test site and keep a backup. Changes to a published page are live at once, so the skills tell Antigravity to ask you first.
- Never type a password into the chat.
- The skills can also start from our themes [Shaderbit](https://github.com/unleash-wp/shaderbit-dev) and [Kerbit](https://github.com/unleash-wp/kerbit-dev). The themes have their own license: your own website and free community projects are free, websites for clients, paid products and SaaS need an Enterprise License, business@unleash-wp.com.

## Help

Ask Antigravity: "Which skills do you have for Easy Fields?" It should name two.

For everything else there is the [handbook](https://support.unleash-wp.com/en/guides/easy-fields/introduction), and [we are happy to help](https://www.unleash-wp.com/en/contact/?topic=support).

Made by [UnleashWP](https://www.unleash-wp.com/en/). [Privacy policy](https://www.unleash-wp.com/en/privacy-policy/). License: [GPL-2.0-or-later](LICENSE).
