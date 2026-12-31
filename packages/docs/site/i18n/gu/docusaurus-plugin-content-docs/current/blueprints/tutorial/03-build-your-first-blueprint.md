---
title: તમારી પહેલી બ્લુપ્રિન્ટ બનાવો
slug: /blueprints/tutorial/build-your-first-blueprint
description: તમારી પહેલી બ્લુપ્રિન્ટ બનાવવા માટેનું સ્ટેપ-બાય-સ્ટેપ ટ્યુટોરિયલ. થીમ્સ અને પ્લગઇન્સ ઇન્સ્ટોલ કરવાનું અને સાઇટની સામગ્રી ઇમ્પોર્ટ કરવાનું શીખો.
---

<!-- Let's build an elementary Blueprint that -->

ચાલો એક સરળ બ્લુપ્રિન્ટ બનાવીએ, જે

<!--
1. Creates a new WordPress site
2. Sets the site title to "My first Blueprint"
3. Installs the _Adventurer_ theme
4. Installs the _Hello Dolly_ plugin from the WordPress plugin directory
5. Installs a custom plugin
6. Changes the site content
-->

1. નવી વર્ડપ્રેસ સાઇટ બનાવે છે
2. સાઇટનું શીર્ષક "My first Blueprint" સેટ કરે છે
3. _Adventurer_ થીમ ઇન્સ્ટોલ કરે છે
4. વર્ડપ્રેસ પ્લગઇન ડિરેક્ટરીમાંથી _Hello Dolly_ પ્લગઇન ઇન્સ્ટોલ કરે છે
5. કસ્ટમ પ્લગઇન ઇન્સ્ટોલ કરે છે
6. સાઇટની સામગ્રી બદલે છે

<!-- ## 1. Create a new WordPress site -->

## 1. નવી વર્ડપ્રેસ સાઇટ બનાવો {#1-create-a-new-wordpress-site}

<!-- Let's start by creating a `blueprint.json` file with the following contents: -->

ચાલો નીચેની સામગ્રી સાથે `blueprint.json` ફાઇલ બનાવીને શરૂઆત કરીએ:

```json
{}
```

<!-- It may seem like nothing is happening, but this Blueprint already spins up a WordPress site with the latest major version. -->

એવું લાગી શકે કે કંઈ થઈ રહ્યું નથી, પરંતુ આ બ્લુપ્રિન્ટ પહેલેથી જ સૌથી નવા મુખ્ય વર્ઝન સાથે વર્ડપ્રેસ સાઇટ શરૂ કરે છે.

<!-- [<kbd> &nbsp; Run Blueprint &nbsp; </kbd>](https://playground.wordpress.net/#{}) -->

[<kbd> &nbsp; બ્લુપ્રિન્ટ ચલાવો &nbsp; </kbd>](https://playground.wordpress.net/#{})

<div class="callout callout-tip">

<!-- **Autocomplete** -->

**ઑટો-કમ્પ્લીટ**

<!-- If you use an IDE, like VS Code or PHPStorm, you can use the [Blueprint JSON Schema](https://playground.wordpress.net/blueprint-schema.json) for an autocompleted Blueprint development experience. Add the following line at the top of your `blueprint.json` file: -->

જો તમે VS Code અથવા PHPStorm જેવા IDE નો ઉપયોગ કરતા હો, તો ઑટો-કમ્પ્લીટ સાથે બ્લુપ્રિન્ટ બનાવવા માટે તમે [બ્લુપ્રિન્ટ JSON સ્કીમા](https://playground.wordpress.net/blueprint-schema.json) નો ઉપયોગ કરી શકો છો. તમારી `blueprint.json` ફાઇલની ટોચ પર નીચેની લાઇન ઉમેરો:

```json
{
	"$schema": "https://playground.wordpress.net/blueprint-schema.json"
}
```

</div>

<!-- Here's what it looks like in VS Code: -->

VS Code માં તે આવું દેખાય છે:

<!-- ![Autocompletion visualized](https://raw.githubusercontent.com/WordPress/wordpress-playground/refs/heads/trunk/packages/docs/site/static/img/blueprints/schema-autocompletion.webp) -->

![ઑટો-કમ્પ્લીશનનું દૃશ્ય](https://raw.githubusercontent.com/WordPress/wordpress-playground/refs/heads/trunk/packages/docs/site/static/img/blueprints/schema-autocompletion.webp)

<!-- ## 2. Set the site title to "My first Blueprint" -->

## 2. સાઇટનું શીર્ષક "My first Blueprint" સેટ કરો {#2-set-the-site-title-to-my-first-blueprint}

<!-- Blueprints consist of a series of [steps](/blueprints/steps) that define how to build a WordPress site. Before you write the first step, declare an empty list of steps: -->

બ્લુપ્રિન્ટ્સ [સ્ટેપ્સ](/blueprints/steps) ની શ્રેણીથી બનેલી હોય છે, જે વર્ડપ્રેસ સાઇટ કેવી રીતે બનાવવી તે વ્યાખ્યાયિત કરે છે. પહેલું સ્ટેપ લખતાં પહેલાં, સ્ટેપ્સની ખાલી યાદી જાહેર કરો:

```json
{
	"$schema": "https://playground.wordpress.net/blueprint-schema.json",
	"steps": []
}
```

<!-- This Blueprint isn't very exciting—it creates the same default site as the empty Blueprint above. Let's do something about it! -->

આ બ્લુપ્રિન્ટ બહુ રોમાંચક નથી—તે ઉપરની ખાલી બ્લુપ્રિન્ટ જેવી જ મૂળભૂત સાઇટ બનાવે છે. ચાલો તેમાં કંઈક કરીએ!

<!-- WordPress stores the site title in the `blogname` option. Add your first step and set that option to "My first Blueprint": -->

વર્ડપ્રેસ સાઇટનું શીર્ષક `blogname` ઓપ્શનમાં સાચવે છે. તમારું પહેલું સ્ટેપ ઉમેરો અને તે ઓપ્શનને "My first Blueprint" પર સેટ કરો:

```json
{
	"$schema": "https://playground.wordpress.net/blueprint-schema.json",
	"steps": [
		{
			"step": "setSiteOptions",
			"options": {
				"blogname": "My first Blueprint"
			}
		}
	]
}
```

<!-- [<kbd> &nbsp; Run Blueprint &nbsp; </kbd>](https://playground.wordpress.net/#eyIkc2NoZW1hIjoiaHR0cHM6Ly9wbGF5Z3JvdW5kLndvcmRwcmVzcy5uZXQvYmx1ZXByaW50LXNjaGVtYS5qc29uIiwic3RlcHMiOlt7InN0ZXAiOiJzZXRTaXRlT3B0aW9ucyIsIm9wdGlvbnMiOnsiYmxvZ25hbWUiOiJNeSBmaXJzdCBCbHVlcHJpbnQifX1dfQ==) -->

[<kbd> &nbsp; બ્લુપ્રિન્ટ ચલાવો &nbsp; </kbd>](https://playground.wordpress.net/#eyIkc2NoZW1hIjoiaHR0cHM6Ly9wbGF5Z3JvdW5kLndvcmRwcmVzcy5uZXQvYmx1ZXByaW50LXNjaGVtYS5qc29uIiwic3RlcHMiOlt7InN0ZXAiOiJzZXRTaXRlT3B0aW9ucyIsIm9wdGlvbnMiOnsiYmxvZ25hbWUiOiJNeSBmaXJzdCBCbHVlcHJpbnQifX1dfQ==)

<!-- The [`setSiteOptions` step](/blueprints/steps#SetSiteOptionsStep) specifies the site options in the WordPress database. The `options` object contains the key-value pairs to set. In this case, you changed the value of the `blogname` key to "My first Blueprint". You can read more about all available steps in the [Blueprint Steps API Reference](/blueprints/steps). -->

[`setSiteOptions` સ્ટેપ](/blueprints/steps#SetSiteOptionsStep) વર્ડપ્રેસ ડેટાબેઝમાં સાઇટના ઓપ્શન્સ સેટ કરે છે. `options` ઑબ્જેક્ટમાં સેટ કરવાની કી-વેલ્યૂ જોડીઓ હોય છે. અહીં તમે `blogname` કીની વેલ્યૂ બદલીને "My first Blueprint" કરી છે. ઉપલબ્ધ બધા સ્ટેપ્સ વિશે તમે [બ્લુપ્રિન્ટ સ્ટેપ્સ API સંદર્ભ](/blueprints/steps) માં વધુ વાંચી શકો છો.

<!-- ### Shorthands -->

### શોર્ટહેન્ડ્સ {#shorthands}

<!-- You can specify some steps using a shorthand syntax. For example, you could write the `setSiteOptions` step like this: -->

તમે કેટલાક સ્ટેપ્સ શોર્ટહેન્ડ સિન્ટેક્સ વડે લખી શકો છો. ઉદાહરણ તરીકે, તમે `setSiteOptions` સ્ટેપ આ રીતે લખી શકો છો:

```json
{
	"$schema": "https://playground.wordpress.net/blueprint-schema.json",
	"siteOptions": {
		"blogname": "My first Blueprint"
	}
}
```

<!-- The shorthand syntax and the step syntax correspond with each other. Every step specified with the shorthand syntax is automatically added at the beginning of the `steps` array in an arbitrary order. Which should you choose? Use shorthands when brevity is your main concern, use steps when you need more control over the order of execution. -->

શોર્ટહેન્ડ સિન્ટેક્સ અને સ્ટેપ સિન્ટેક્સ એકબીજાને અનુરૂપ છે. શોર્ટહેન્ડ સિન્ટેક્સ વડે લખેલું દરેક સ્ટેપ `steps` એરેની શરૂઆતમાં કોઈપણ ક્રમમાં આપમેળે ઉમેરાય છે. તમારે કયું પસંદ કરવું જોઈએ? જ્યારે ટૂંકાણ તમારા માટે સૌથી મહત્વનું હોય ત્યારે શોર્ટહેન્ડ્સ વાપરો, અને જ્યારે ચાલવાના ક્રમ પર વધુ નિયંત્રણ જોઈતું હોય ત્યારે સ્ટેપ્સ વાપરો.

<!-- ## 3. Install the _Adventurer_ theme -->

## 3. _Adventurer_ થીમ ઇન્સ્ટોલ કરો {#3-install-the-adventurer-theme}

<!-- Adventurer is an open-source theme [available in the WordPress theme directory](https://wordpress.org/themes/adventurer/). Let's install it using the [`installTheme` step](/blueprints/steps#InstallThemeStep): -->

Adventurer એ [વર્ડપ્રેસ થીમ ડિરેક્ટરીમાં ઉપલબ્ધ](https://wordpress.org/themes/adventurer/) ઓપન-સોર્સ થીમ છે. ચાલો [`installTheme` સ્ટેપ](/blueprints/steps#InstallThemeStep) વડે તેને ઇન્સ્ટોલ કરીએ:

```json
{
	"siteOptions": {
		"blogname": "My first Blueprint"
	},
	"steps": [
		{
			"step": "installTheme",
			"themeData": {
				"resource": "wordpress.org/themes",
				"slug": "adventurer"
			}
		}
	]
}
```

<!-- [<kbd> &nbsp; Run Blueprint &nbsp; </kbd>](https://playground.wordpress.net/#eyJzaXRlT3B0aW9ucyI6eyJibG9nbmFtZSI6Ik15IGZpcnN0IEJsdWVwcmludCJ9LCJzdGVwcyI6W3sic3RlcCI6Imluc3RhbGxUaGVtZSIsInRoZW1lRGF0YSI6eyJyZXNvdXJjZSI6IndvcmRwcmVzcy5vcmcvdGhlbWVzIiwic2x1ZyI6ImFkdmVudHVyZXIifX1dfQ==) -->

[<kbd> &nbsp; બ્લુપ્રિન્ટ ચલાવો &nbsp; </kbd>](https://playground.wordpress.net/#eyJzaXRlT3B0aW9ucyI6eyJibG9nbmFtZSI6Ik15IGZpcnN0IEJsdWVwcmludCJ9LCJzdGVwcyI6W3sic3RlcCI6Imluc3RhbGxUaGVtZSIsInRoZW1lRGF0YSI6eyJyZXNvdXJjZSI6IndvcmRwcmVzcy5vcmcvdGhlbWVzIiwic2x1ZyI6ImFkdmVudHVyZXIifX1dfQ==)

<!-- The site should now look like the screenshot below: -->

સાઇટ હવે નીચેના સ્ક્રીનશૉટ જેવી દેખાવી જોઈએ:

<!-- ![Site with the adventurer theme](https://raw.githubusercontent.com/WordPress/wordpress-playground/refs/heads/trunk/packages/docs/site/static/img/blueprints/installed-adventurer-theme.webp) -->

![Adventurer થીમવાળી સાઇટ](https://raw.githubusercontent.com/WordPress/wordpress-playground/refs/heads/trunk/packages/docs/site/static/img/blueprints/installed-adventurer-theme.webp)

<!-- ### Resources -->

### સંસાધનો {#resources}

<!-- The `themeData` defines a [resource](/blueprints/steps/resources) and references an external file required to complete the step. Playground supports different types of resources, including -->

`themeData` એક [સંસાધન](/blueprints/steps/resources) વ્યાખ્યાયિત કરે છે અને સ્ટેપ પૂરું કરવા માટે જરૂરી બાહ્ય ફાઇલનો સંદર્ભ આપે છે. પ્લેગ્રાઉન્ડ વિવિધ પ્રકારના સંસાધનોને સપોર્ટ કરે છે, જેમાં સામેલ છે

<!--
- `url`,
- `wordpress.org/themes`,
- `wordpress.org/plugins`,
- `vfs`(virtual file system), or
- `literal`.
-->

- `url`,
- `wordpress.org/themes`,
- `wordpress.org/plugins`,
- `vfs` (વર્ચ્યુઅલ ફાઇલસિસ્ટમ), અથવા
- `literal`.

<!-- The example uses the `wordpress.org/themes` resource, which requires a `slug` identical to the one used in WordPress theme directory: -->

આ ઉદાહરણ `wordpress.org/themes` સંસાધનનો ઉપયોગ કરે છે. તેમાં `slug` વર્ડપ્રેસ થીમ ડિરેક્ટરીમાં વપરાયેલા સ્લગ જેવું જ હોવું જોઈએ:

<!-- In this case, `https://wordpress.org/themes/<slug>/` becomes `https://wordpress.org/themes/adventurer/`. -->

અહીં, `https://wordpress.org/themes/<slug>/` બદલાઈને `https://wordpress.org/themes/adventurer/` બને છે.

<div class="callout callout-info">

<!-- Learn more about the supported resources in the [Blueprint Resources API Reference](/blueprints/steps/resources/). -->

સપોર્ટેડ સંસાધનો વિશે વધુ જાણવા માટે [બ્લુપ્રિન્ટ સંસાધનો API સંદર્ભ](/blueprints/steps/resources/) જુઓ.

</div>

<!-- ## 4. Install the _Hello Dolly_ plugin -->

## 4. _Hello Dolly_ પ્લગઇન ઇન્સ્ટોલ કરો {#4-install-the-hello-dolly-plugin}

<!-- A classic WordPress plugin that displays random lyrics from the song "Hello, Dolly!" in the admin dashboard. Let's install it using the [`installPlugin` step](/blueprints/steps#InstallPluginStep): -->

આ એક ક્લાસિક વર્ડપ્રેસ પ્લગઇન છે, જે એડમિન ડેશબોર્ડમાં "Hello, Dolly!" ગીતની પંક્તિઓ રેન્ડમ રીતે બતાવે છે. ચાલો [`installPlugin` સ્ટેપ](/blueprints/steps#InstallPluginStep) વડે તેને ઇન્સ્ટોલ કરીએ:

```json
{
	"siteOptions": {
		"blogname": "My first Blueprint"
	},
	"steps": [
		{
			"step": "installTheme",
			"themeData": {
				"resource": "wordpress.org/themes",
				"slug": "adventurer"
			}
		},
		{
			"step": "installPlugin",
			"pluginData": {
				"resource": "wordpress.org/plugins",
				"slug": "hello-dolly"
			}
		}
	]
}
```

<!-- [<kbd> &nbsp; Run Blueprint &nbsp; </kbd>](https://playground.wordpress.net/#eyJzaXRlT3B0aW9ucyI6eyJibG9nbmFtZSI6Ik15IGZpcnN0IEJsdWVwcmludCJ9LCJzdGVwcyI6W3sic3RlcCI6Imluc3RhbGxUaGVtZSIsInRoZW1lRGF0YSI6eyJyZXNvdXJjZSI6IndvcmRwcmVzcy5vcmcvdGhlbWVzIiwic2x1ZyI6ImFkdmVudHVyZXIifX0seyJzdGVwIjoiaW5zdGFsbFBsdWdpbiIsInBsdWdpbkRhdGEiOnsicmVzb3VyY2UiOiJ3b3JkcHJlc3Mub3JnL3BsdWdpbnMiLCJzbHVnIjoiaGVsbG8tZG9sbHkifX1dfQ==) -->

[<kbd> &nbsp; બ્લુપ્રિન્ટ ચલાવો &nbsp; </kbd>](https://playground.wordpress.net/#eyJzaXRlT3B0aW9ucyI6eyJibG9nbmFtZSI6Ik15IGZpcnN0IEJsdWVwcmludCJ9LCJzdGVwcyI6W3sic3RlcCI6Imluc3RhbGxUaGVtZSIsInRoZW1lRGF0YSI6eyJyZXNvdXJjZSI6IndvcmRwcmVzcy5vcmcvdGhlbWVzIiwic2x1ZyI6ImFkdmVudHVyZXIifX0seyJzdGVwIjoiaW5zdGFsbFBsdWdpbiIsInBsdWdpbkRhdGEiOnsicmVzb3VyY2UiOiJ3b3JkcHJlc3Mub3JnL3BsdWdpbnMiLCJzbHVnIjoiaGVsbG8tZG9sbHkifX1dfQ==)

<!-- The Hello Dolly plugin is now installed and activated. -->

Hello Dolly પ્લગઇન હવે ઇન્સ્ટોલ અને સક્રિય થઈ ગયું છે.

<!-- Like the `themeData`, the `pluginData` defines a reference to an external file required for the step. The example uses the `wordpress.org/plugins` resource to install the plugin with the matching `slug` from the WordPress plugin directory. -->

`themeData` ની જેમ, `pluginData` પણ સ્ટેપ માટે જરૂરી બાહ્ય ફાઇલનો સંદર્ભ વ્યાખ્યાયિત કરે છે. આ ઉદાહરણ વર્ડપ્રેસ પ્લગઇન ડિરેક્ટરીમાંથી મેળ ખાતા `slug` વાળું પ્લગઇન ઇન્સ્ટોલ કરવા માટે `wordpress.org/plugins` સંસાધનનો ઉપયોગ કરે છે.

<!-- ## 5. Install a custom plugin -->

## 5. કસ્ટમ પ્લગઇન ઇન્સ્ટોલ કરો {#5-install-a-custom-plugin}

<!-- Let's install a custom WordPress plugin that adds a message to the admin dashboard: -->

ચાલો એક કસ્ટમ વર્ડપ્રેસ પ્લગઇન ઇન્સ્ટોલ કરીએ, જે એડમિન ડેશબોર્ડમાં સંદેશ ઉમેરે છે:

```php
<?php
/*
Plugin Name: "Hello" on the Dashboard
Description: A custom plugin to showcase WordPress Blueprints
Version: 1.0
Author: WordPress Contributors
*/

function my_custom_plugin() {
    echo '<h1>Hello from My Custom Plugin!</h1>';
}

add_action('admin_notices', 'my_custom_plugin');
```

<!-- You can use the [installPlugin](/blueprints/steps#InstallPluginStep), but that requires creating a ZIP file. Let's start with something different to see if the plugin works: -->

તમે [installPlugin](/blueprints/steps#InstallPluginStep) નો ઉપયોગ કરી શકો છો, પરંતુ તેના માટે ZIP ફાઇલ બનાવવી પડે છે. પ્લગઇન કામ કરે છે કે નહીં તે જોવા માટે, ચાલો કંઈક અલગ રીતે શરૂઆત કરીએ:

<!--
1. Create a `wp-content/plugins/hello-from-the-dashboard` directory using the [`mkdir` step](/blueprints/steps#MkdirStep).
2. Write a `plugin.php` file using the [`writeFile` step](/blueprints/steps#WriteFileStep).
3. Activate the plugin using the [`activatePlugin` step](/blueprints/steps#ActivatePluginStep).
-->

1. [`mkdir` સ્ટેપ](/blueprints/steps#MkdirStep) વડે `wp-content/plugins/hello-from-the-dashboard` ડિરેક્ટરી બનાવો.
2. [`writeFile` સ્ટેપ](/blueprints/steps#WriteFileStep) વડે `plugin.php` ફાઇલ લખો.
3. [`activatePlugin` સ્ટેપ](/blueprints/steps#ActivatePluginStep) વડે પ્લગઇન સક્રિય કરો.

<!-- Here's what that looks like in a Blueprint: -->

બ્લુપ્રિન્ટમાં તે આવું દેખાય છે:

```json
{
	"steps": [
		{
			"step": "mkdir",
			"path": "/wordpress/wp-content/plugins/hello-from-the-dashboard"
		},
		{
			"step": "writeFile",
			"path": "/wordpress/wp-content/plugins/hello-from-the-dashboard/plugin.php",
			"data": "<?php\n/*\nPlugin Name: \"Hello\" on the Dashboard\nDescription: A custom plugin to showcase WordPress Blueprints\nVersion: 1.0\nAuthor: WordPress Contributors\n*/\n\nfunction my_custom_plugin() {\n    echo '<h1>Hello from My Custom Plugin!</h1>';\n}\n\nadd_action('admin_notices', 'my_custom_plugin');"
		},
		{
			"step": "activatePlugin",
			"pluginPath": "hello-from-the-dashboard/plugin.php"
		}
	]
}
```

<!-- The last thing to do is log the user in as an admin. You can do that with a shorthand of the [`login` step](/blueprints/steps#LoginStep): -->

છેલ્લું કામ વપરાશકર્તાને એડમિન તરીકે લોગ ઇન કરવાનું છે. તમે તે [`login` સ્ટેપ](/blueprints/steps#LoginStep) ના શોર્ટહેન્ડ વડે કરી શકો છો:

```json
{
	"login": true
}
```

<!-- Here's the complete Blueprint: -->

સંપૂર્ણ બ્લુપ્રિન્ટ અહીં છે:

```json
{
	"$schema": "https://playground.wordpress.net/blueprint-schema.json",
	"login": true,
	"siteOptions": {
		"blogname": "My first Blueprint"
	},
	"steps": [
		{
			"step": "installTheme",
			"themeData": {
				"resource": "wordpress.org/themes",
				"slug": "adventurer"
			}
		},
		{
			"step": "installPlugin",
			"pluginData": {
				"resource": "wordpress.org/plugins",
				"slug": "hello-dolly"
			}
		},
		{
			"step": "mkdir",
			"path": "/wordpress/wp-content/plugins/hello-from-the-dashboard"
		},
		{
			"step": "writeFile",
			"path": "/wordpress/wp-content/plugins/hello-from-the-dashboard/plugin.php",
			"data": "<?php\n/*\nPlugin Name: \"Hello\" on the Dashboard\nDescription: A custom plugin to showcase WordPress Blueprints\nVersion: 1.0\nAuthor: WordPress Contributors\n*/\n\nfunction my_custom_plugin() {\n    echo '<h1>Hello from My Custom Plugin!</h1>';\n}\n\nadd_action('admin_notices', 'my_custom_plugin');"
		},
		{
			"step": "activatePlugin",
			"pluginPath": "hello-from-the-dashboard/plugin.php"
		}
	]
}
```

<!-- [<kbd> &nbsp; Run Blueprint &nbsp; </kbd>](https://playground.wordpress.net/#eyIkc2NoZW1hIjoiaHR0cHM6Ly9wbGF5Z3JvdW5kLndvcmRwcmVzcy5uZXQvYmx1ZXByaW50LXNjaGVtYS5qc29uIiwibG9naW4iOnRydWUsInNpdGVPcHRpb25zIjp7ImJsb2duYW1lIjoiTXkgZmlyc3QgQmx1ZXByaW50In0sInN0ZXBzIjpbeyJzdGVwIjoiaW5zdGFsbFRoZW1lIiwidGhlbWVEYXRhIjp7InJlc291cmNlIjoid29yZHByZXNzLm9yZy90aGVtZXMiLCJzbHVnIjoiYWR2ZW50dXJlciJ9fSx7InN0ZXAiOiJpbnN0YWxsUGx1Z2luIiwicGx1Z2luRGF0YSI6eyJyZXNvdXJjZSI6IndvcmRwcmVzcy5vcmcvcGx1Z2lucyIsInNsdWciOiJoZWxsby1kb2xseSJ9fSx7InN0ZXAiOiJta2RpciIsInBhdGgiOiIvd29yZHByZXNzL3dwLWNvbnRlbnQvcGx1Z2lucy9oZWxsby1mcm9tLXRoZS1kYXNoYm9hcmQifSx7InN0ZXAiOiJ3cml0ZUZpbGUiLCJwYXRoIjoiL3dvcmRwcmVzcy93cC1jb250ZW50L3BsdWdpbnMvaGVsbG8tZnJvbS10aGUtZGFzaGJvYXJkL3BsdWdpbi5waHAiLCJkYXRhIjoiPD9waHBcbi8qXG5QbHVnaW4gTmFtZTogXCJIZWxsb1wiIG9uIHRoZSBEYXNoYm9hcmRcbkRlc2NyaXB0aW9uOiBBIGN1c3RvbSBwbHVnaW4gdG8gc2hvd2Nhc2UgV29yZFByZXNzIEJsdWVwcmludHNcblZlcnNpb246IDEuMFxuQXV0aG9yOiBXb3JkUHJlc3MgQ29udHJpYnV0b3JzXG4qL1xuXG5mdW5jdGlvbiBteV9jdXN0b21fcGx1Z2luKCkge1xuICAgIGVjaG8gJzxoMT5IZWxsbyBmcm9tIE15IEN1c3RvbSBQbHVnaW4hPC9oMT4nO1xufVxuXG5hZGRfYWN0aW9uKCdhZG1pbl9ub3RpY2VzJywgJ215X2N1c3RvbV9wbHVnaW4nKTsifSx7InN0ZXAiOiJhY3RpdmF0ZVBsdWdpbiIsInBsdWdpblBhdGgiOiJoZWxsby1mcm9tLXRoZS1kYXNoYm9hcmQvcGx1Z2luLnBocCJ9XX0=) -->

[<kbd> &nbsp; બ્લુપ્રિન્ટ ચલાવો &nbsp; </kbd>](https://playground.wordpress.net/#eyIkc2NoZW1hIjoiaHR0cHM6Ly9wbGF5Z3JvdW5kLndvcmRwcmVzcy5uZXQvYmx1ZXByaW50LXNjaGVtYS5qc29uIiwibG9naW4iOnRydWUsInNpdGVPcHRpb25zIjp7ImJsb2duYW1lIjoiTXkgZmlyc3QgQmx1ZXByaW50In0sInN0ZXBzIjpbeyJzdGVwIjoiaW5zdGFsbFRoZW1lIiwidGhlbWVEYXRhIjp7InJlc291cmNlIjoid29yZHByZXNzLm9yZy90aGVtZXMiLCJzbHVnIjoiYWR2ZW50dXJlciJ9fSx7InN0ZXAiOiJpbnN0YWxsUGx1Z2luIiwicGx1Z2luRGF0YSI6eyJyZXNvdXJjZSI6IndvcmRwcmVzcy5vcmcvcGx1Z2lucyIsInNsdWciOiJoZWxsby1kb2xseSJ9fSx7InN0ZXAiOiJta2RpciIsInBhdGgiOiIvd29yZHByZXNzL3dwLWNvbnRlbnQvcGx1Z2lucy9oZWxsby1mcm9tLXRoZS1kYXNoYm9hcmQifSx7InN0ZXAiOiJ3cml0ZUZpbGUiLCJwYXRoIjoiL3dvcmRwcmVzcy93cC1jb250ZW50L3BsdWdpbnMvaGVsbG8tZnJvbS10aGUtZGFzaGJvYXJkL3BsdWdpbi5waHAiLCJkYXRhIjoiPD9waHBcbi8qXG5QbHVnaW4gTmFtZTogXCJIZWxsb1wiIG9uIHRoZSBEYXNoYm9hcmRcbkRlc2NyaXB0aW9uOiBBIGN1c3RvbSBwbHVnaW4gdG8gc2hvd2Nhc2UgV29yZFByZXNzIEJsdWVwcmludHNcblZlcnNpb246IDEuMFxuQXV0aG9yOiBXb3JkUHJlc3MgQ29udHJpYnV0b3JzXG4qL1xuXG5mdW5jdGlvbiBteV9jdXN0b21fcGx1Z2luKCkge1xuICAgIGVjaG8gJzxoMT5IZWxsbyBmcm9tIE15IEN1c3RvbSBQbHVnaW4hPC9oMT4nO1xufVxuXG5hZGRfYWN0aW9uKCdhZG1pbl9ub3RpY2VzJywgJ215X2N1c3RvbV9wbHVnaW4nKTsifSx7InN0ZXAiOiJhY3RpdmF0ZVBsdWdpbiIsInBsdWdpblBhdGgiOiJoZWxsby1mcm9tLXRoZS1kYXNoYm9hcmQvcGx1Z2luLnBocCJ9XX0=)

<!-- That's what it looks like when you navigate to the dashboard: -->

જ્યારે તમે ડેશબોર્ડ પર જાઓ, ત્યારે તે આવું દેખાય છે:

<!-- ![Site with the custom plugin](https://raw.githubusercontent.com/WordPress/wordpress-playground/refs/heads/trunk/packages/docs/site/static/img/blueprints/installed-custom-plugin.webp) -->

![કસ્ટમ પ્લગઇનવાળી સાઇટ](https://raw.githubusercontent.com/WordPress/wordpress-playground/refs/heads/trunk/packages/docs/site/static/img/blueprints/installed-custom-plugin.webp)

<!-- ### Create a plugin and zip it -->

### પ્લગઇન બનાવો અને તેને ZIP કરો {#create-a-plugin-and-zip-it}

<!-- Encoding PHP files as `JSON` can be useful for quick testing, but it's inconvenient and difficult to read. Instead, create a file with the plugin code, compress it, and use the `ZIP` file as the `resource` in the [`installPlugin` step](/blueprints/steps#InstallPluginStep) to install it (the path in the `URL` should match the one in your GitHub repository): -->

PHP ફાઇલોને `JSON` તરીકે એન્કોડ કરવી ઝડપી પરીક્ષણ માટે ઉપયોગી થઈ શકે છે, પરંતુ તે અગવડભર્યું અને વાંચવામાં મુશ્કેલ છે. તેના બદલે, પ્લગઇનના કોડ સાથે ફાઇલ બનાવો, તેને કમ્પ્રેસ કરો, અને તેને ઇન્સ્ટોલ કરવા માટે [`installPlugin` સ્ટેપ](/blueprints/steps#InstallPluginStep) માં `ZIP` ફાઇલનો `resource` તરીકે ઉપયોગ કરો (`URL` માંનો પાથ તમારી GitHub રિપોઝીટરીના પાથ સાથે મેળ ખાવો જોઈએ):

```json
{
	"$schema": "https://playground.wordpress.net/blueprint-schema.json",
	"login": true,
	"siteOptions": {
		"blogname": "My first Blueprint"
	},
	"steps": [
		{
			"step": "installTheme",
			"themeData": {
				"resource": "wordpress.org/themes",
				"slug": "adventurer"
			}
		},
		{
			"step": "installPlugin",
			"pluginData": {
				"resource": "wordpress.org/plugins",
				"slug": "hello-dolly"
			}
		},
		{
			"step": "installPlugin",
			"pluginData": {
				"resource": "url",
				"url": "https://raw.githubusercontent.com/wordpress/blueprints/trunk/docs/assets/hello-from-the-dashboard.zip"
			}
		}
	]
}
```

<!-- You can shorten that Blueprint even more using the shorthand syntax: -->

તમે શોર્ટહેન્ડ સિન્ટેક્સ વડે તે બ્લુપ્રિન્ટને હજી વધુ ટૂંકી કરી શકો છો:

```json
{
	"$schema": "https://playground.wordpress.net/blueprint-schema.json",
	"login": true,
	"siteOptions": {
		"blogname": "My first Blueprint"
	},
	"plugins": ["hello-dolly", "https://raw.githubusercontent.com/wordpress/blueprints/trunk/docs/assets/hello-from-the-dashboard.zip"],
	"steps": [
		{
			"step": "installTheme",
			"themeData": {
				"resource": "wordpress.org/themes",
				"slug": "adventurer"
			}
		}
	]
}
```

<!-- [<kbd> &nbsp; Run Blueprint &nbsp; </kbd>](https://playground.wordpress.net/#eyIkc2NoZW1hIjoiaHR0cHM6Ly9wbGF5Z3JvdW5kLndvcmRwcmVzcy5uZXQvYmx1ZXByaW50LXNjaGVtYS5qc29uIiwibG9naW4iOnRydWUsInNpdGVPcHRpb25zIjp7ImJsb2duYW1lIjoiTXkgZmlyc3QgQmx1ZXByaW50In0sInBsdWdpbnMiOlsiaGVsbG8tZG9sbHkiLCJodHRwczovL3Jhdy5naXRodWJ1c2VyY29udGVudC5jb20vd29yZHByZXNzL2JsdWVwcmludHMvdHJ1bmsvZG9jcy9hc3NldHMvaGVsbG8tZnJvbS10aGUtZGFzaGJvYXJkLnppcCJdLCJzdGVwcyI6W3sic3RlcCI6Imluc3RhbGxUaGVtZSIsInRoZW1lRGF0YSI6eyJyZXNvdXJjZSI6IndvcmRwcmVzcy5vcmcvdGhlbWVzIiwic2x1ZyI6ImFkdmVudHVyZXIifX1dfQ==) -->

[<kbd> &nbsp; બ્લુપ્રિન્ટ ચલાવો &nbsp; </kbd>](https://playground.wordpress.net/#eyIkc2NoZW1hIjoiaHR0cHM6Ly9wbGF5Z3JvdW5kLndvcmRwcmVzcy5uZXQvYmx1ZXByaW50LXNjaGVtYS5qc29uIiwibG9naW4iOnRydWUsInNpdGVPcHRpb25zIjp7ImJsb2duYW1lIjoiTXkgZmlyc3QgQmx1ZXByaW50In0sInBsdWdpbnMiOlsiaGVsbG8tZG9sbHkiLCJodHRwczovL3Jhdy5naXRodWJ1c2VyY29udGVudC5jb20vd29yZHByZXNzL2JsdWVwcmludHMvdHJ1bmsvZG9jcy9hc3NldHMvaGVsbG8tZnJvbS10aGUtZGFzaGJvYXJkLnppcCJdLCJzdGVwcyI6W3sic3RlcCI6Imluc3RhbGxUaGVtZSIsInRoZW1lRGF0YSI6eyJyZXNvdXJjZSI6IndvcmRwcmVzcy5vcmcvdGhlbWVzIiwic2x1ZyI6ImFkdmVudHVyZXIifX1dfQ==)

<!-- ## 6. Change the site content -->

## 6. સાઇટની સામગ્રી બદલો {#6-change-the-site-content}

<!-- Finally, let's delete the default content of the site and import a new one from a WordPress export file (WXR). -->

છેલ્લે, ચાલો સાઇટની મૂળભૂત સામગ્રી ડિલીટ કરીએ અને વર્ડપ્રેસ એક્સપોર્ટ ફાઇલ (WXR) માંથી નવી સામગ્રી ઇમ્પોર્ટ કરીએ.

<!-- ### Delete the old content -->

### જૂની સામગ્રી ડિલીટ કરો {#delete-the-old-content}

<!-- There isn't a Blueprint step to delete the default content, but you can do that with a snippet of PHP code: -->

મૂળભૂત સામગ્રી ડિલીટ કરવા માટે કોઈ બ્લુપ્રિન્ટ સ્ટેપ નથી, પરંતુ તમે PHP કોડના નાના ભાગ વડે તે કરી શકો છો:

```php
<?php
require '/wordpress/wp-load.php';

// Delete all posts and pages
$posts = get_posts(array(
    'numberposts' => -1,
    'post_type' => array('post', 'page'),
    'post_status' => 'any'
));

foreach ($posts as $post) {
    wp_delete_post($post->ID, true);
}
```

<!-- To run that code during the site setup, use the [`runPHP` step](/blueprints/steps#RunPHPStep): -->

સાઇટના સેટઅપ દરમિયાન તે કોડ ચલાવવા માટે, [`runPHP` સ્ટેપ](/blueprints/steps#RunPHPStep) નો ઉપયોગ કરો:

```json
{
	"steps": [
		{
			"step": "runPHP",
			"code": "<?php\nrequire '/wordpress/wp-load.php';\n\n$posts = get_posts(array(\n    'numberposts' => -1,\n    'post_type' => array('post', 'page'),\n    'post_status' => 'any'\n));\n\nforeach ($posts as $post) {\n    wp_delete_post($post->ID, true);\n}"
		}
	]
}
```

<!-- ### Import the new content -->

### નવી સામગ્રી ઇમ્પોર્ટ કરો {#import-the-new-content}

<!-- Let's use the [`importWxr` step](/blueprints/steps#ImportWxrStep) to import a WordPress export (`WXR`) file that helps test WordPress themes. The file is available in the [WordPress/theme-test-data](https://github.com/WordPress/theme-test-data) repository, and you can access it via its `raw.githubusercontent.com` address: [https://raw.githubusercontent.com/WordPress/theme-test-data/master/themeunittestdata.wordpress.xml](https://raw.githubusercontent.com/WordPress/theme-test-data/master/themeunittestdata.wordpress.xml). -->

ચાલો [`importWxr` સ્ટેપ](/blueprints/steps#ImportWxrStep) વડે વર્ડપ્રેસ એક્સપોર્ટ (`WXR`) ફાઇલ ઇમ્પોર્ટ કરીએ, જે વર્ડપ્રેસ થીમ્સનું પરીક્ષણ કરવામાં મદદ કરે છે. આ ફાઇલ [WordPress/theme-test-data](https://github.com/WordPress/theme-test-data) રિપોઝીટરીમાં ઉપલબ્ધ છે, અને તમે તેને તેના `raw.githubusercontent.com` સરનામા પરથી ઍક્સેસ કરી શકો છો: [https://raw.githubusercontent.com/WordPress/theme-test-data/master/themeunittestdata.wordpress.xml](https://raw.githubusercontent.com/WordPress/theme-test-data/master/themeunittestdata.wordpress.xml).

<!-- Here's what the final Blueprint looks like: -->

અંતિમ બ્લુપ્રિન્ટ આવી દેખાય છે:

```json
{
	"$schema": "https://playground.wordpress.net/blueprint-schema.json",
	"login": true,
	"siteOptions": {
		"blogname": "My first Blueprint"
	},
	"plugins": ["hello-dolly", "https://raw.githubusercontent.com/wordpress/blueprints/trunk/docs/assets/hello-from-the-dashboard.zip"],
	"steps": [
		{
			"step": "installTheme",
			"themeData": {
				"resource": "wordpress.org/themes",
				"slug": "adventurer"
			}
		},
		{
			"step": "runPHP",
			"code": "<?php\nrequire '/wordpress/wp-load.php';\n\n$posts = get_posts(array(\n    'numberposts' => -1,\n    'post_type' => array('post', 'page'),\n    'post_status' => 'any'\n));\n\nforeach ($posts as $post) {\n    wp_delete_post($post->ID, true);\n}"
		},
		{
			"step": "importWxr",
			"file": {
				"resource": "url",
				"url": "https://raw.githubusercontent.com/WordPress/theme-test-data/master/themeunittestdata.wordpress.xml"
			}
		}
	]
}
```

<!-- [<kbd> &nbsp; Run Blueprint &nbsp; </kbd>](https://playground.wordpress.net/#eyIkc2NoZW1hIjoiaHR0cHM6Ly9wbGF5Z3JvdW5kLndvcmRwcmVzcy5uZXQvYmx1ZXByaW50LXNjaGVtYS5qc29uIiwibG9naW4iOnRydWUsInNpdGVPcHRpb25zIjp7ImJsb2duYW1lIjoiTXkgZmlyc3QgQmx1ZXByaW50In0sInBsdWdpbnMiOlsiaGVsbG8tZG9sbHkiLCJodHRwczovL3Jhdy5naXRodWJ1c2VyY29udGVudC5jb20vd29yZHByZXNzL2JsdWVwcmludHMvdHJ1bmsvZG9jcy9hc3NldHMvaGVsbG8tZnJvbS10aGUtZGFzaGJvYXJkLnppcCJdLCJzdGVwcyI6W3sic3RlcCI6Imluc3RhbGxUaGVtZSIsInRoZW1lRGF0YSI6eyJyZXNvdXJjZSI6IndvcmRwcmVzcy5vcmcvdGhlbWVzIiwic2x1ZyI6ImFkdmVudHVyZXIifX0seyJzdGVwIjoicnVuUEhQIiwiY29kZSI6Ijw/cGhwXG5yZXF1aXJlICcvd29yZHByZXNzL3dwLWxvYWQucGhwJztcblxuJHBvc3RzID0gZ2V0X3Bvc3RzKGFycmF5KFxuICAgICdudW1iZXJwb3N0cycgPT4gLTEsXG4gICAgJ3Bvc3RfdHlwZScgPT4gYXJyYXkoJ3Bvc3QnLCAncGFnZScpLFxuICAgICdwb3N0X3N0YXR1cycgPT4gJ2FueSdcbikpO1xuXG5mb3JlYWNoICgkcG9zdHMgYXMgJHBvc3QpIHtcbiAgICB3cF9kZWxldGVfcG9zdCgkcG9zdC0+SUQsIHRydWUpO1xufSJ9LHsic3RlcCI6ImltcG9ydFd4ciIsImZpbGUiOnsicmVzb3VyY2UiOiJ1cmwiLCJ1cmwiOiJodHRwczovL3Jhdy5naXRodWJ1c2VyY29udGVudC5jb20vV29yZFByZXNzL3RoZW1lLXRlc3QtZGF0YS9tYXN0ZXIvdGhlbWV1bml0dGVzdGRhdGEud29yZHByZXNzLnhtbCJ9fV19) -->

[<kbd> &nbsp; બ્લુપ્રિન્ટ ચલાવો &nbsp; </kbd>](https://playground.wordpress.net/#eyIkc2NoZW1hIjoiaHR0cHM6Ly9wbGF5Z3JvdW5kLndvcmRwcmVzcy5uZXQvYmx1ZXByaW50LXNjaGVtYS5qc29uIiwibG9naW4iOnRydWUsInNpdGVPcHRpb25zIjp7ImJsb2duYW1lIjoiTXkgZmlyc3QgQmx1ZXByaW50In0sInBsdWdpbnMiOlsiaGVsbG8tZG9sbHkiLCJodHRwczovL3Jhdy5naXRodWJ1c2VyY29udGVudC5jb20vd29yZHByZXNzL2JsdWVwcmludHMvdHJ1bmsvZG9jcy9hc3NldHMvaGVsbG8tZnJvbS10aGUtZGFzaGJvYXJkLnppcCJdLCJzdGVwcyI6W3sic3RlcCI6Imluc3RhbGxUaGVtZSIsInRoZW1lRGF0YSI6eyJyZXNvdXJjZSI6IndvcmRwcmVzcy5vcmcvdGhlbWVzIiwic2x1ZyI6ImFkdmVudHVyZXIifX0seyJzdGVwIjoicnVuUEhQIiwiY29kZSI6Ijw/cGhwXG5yZXF1aXJlICcvd29yZHByZXNzL3dwLWxvYWQucGhwJztcblxuJHBvc3RzID0gZ2V0X3Bvc3RzKGFycmF5KFxuICAgICdudW1iZXJwb3N0cycgPT4gLTEsXG4gICAgJ3Bvc3RfdHlwZScgPT4gYXJyYXkoJ3Bvc3QnLCAncGFnZScpLFxuICAgICdwb3N0X3N0YXR1cycgPT4gJ2FueSdcbikpO1xuXG5mb3JlYWNoICgkcG9zdHMgYXMgJHBvc3QpIHtcbiAgICB3cF9kZWxldGVfcG9zdCgkcG9zdC0+SUQsIHRydWUpO1xufSJ9LHsic3RlcCI6ImltcG9ydFd4ciIsImZpbGUiOnsicmVzb3VyY2UiOiJ1cmwiLCJ1cmwiOiJodHRwczovL3Jhdy5naXRodWJ1c2VyY29udGVudC5jb20vV29yZFByZXNzL3RoZW1lLXRlc3QtZGF0YS9tYXN0ZXIvdGhlbWV1bml0dGVzdGRhdGEud29yZHByZXNzLnhtbCJ9fV19)

<!-- And that's it. Congratulations on creating your first Blueprint! 🥳 -->

બસ, આટલું જ. તમારી પહેલી બ્લુપ્રિન્ટ બનાવવા બદલ અભિનંદન! 🥳
