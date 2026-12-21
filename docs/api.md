# auro-lockup

Pairs the Alaska Airlines logo with a product title and subtitle for the header of an Alaska Airlines extended experience, such as a partner service.

**Key capabilities**
- **Product title and subtitle**: The `title` and `subtitle` slots show the product name and a short line under it.
- **Dark backgrounds**: `appearance="inverse"` switches to colors that read on dark backgrounds.
- **oneworld logo**: `variant="oneworld"` shows the oneworld logo in place of the title and subtitle.
- **Links to your site**: `path` sets where the lockup links, `/` by default.

**Example:**
```html
<auro-lockup>
  <span slot="title">Product name</span>
  <span slot="subtitle">Powered by partner name</span>
</auro-lockup>
```

### Properties and attributes

| Properties | Attributes | Modifiers | Type                   | Default | Category | Relevant when            | Description                                                                                                                                                     |
| ---------- | ---------- | --------- | ---------------------- | ------- | -------- | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| appearance | appearance |           | `default` \| `inverse` |         | ui       |                          | Sets the lockup's colors to match its background. Use `inverse` on dark backgrounds, and leave it unset or use `default` on light backgrounds.                  |
| standard   | standard   |           | boolean                |         | ui       | `variant === 'oneworld'` | Shows the Alaska Airlines logo without its tagline in place of the logo with the tagline.<br>Applies only when `variant="oneworld"`.                            |
| variant    | variant    |           | `oneworld`             |         | ui       |                          | Sets the lockup's layout. Use `oneworld` to show the oneworld logo in place of the divider, title, and subtitle. Leave it unset to show the title and subtitle. |
| path       | path       |           | string                 | `/`     | behavior |                          | Sets the page the lockup links to, such as your product's home page (the link's `href`).                                                                        |

### Methods

| Name     | Parameters                                                    | Return | Description                                              |
| -------- | ------------------------------------------------------------- | ------ | -------------------------------------------------------- |
| register | `name` (string) - The tag name to register the element under. |        | Registers the element with the browser under a tag name. |

### Slots

| Name     | Category | Relevant when            | Description                                                                                                        |
| -------- | -------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| subtitle | ui       | `variant !== 'oneworld'` | A short line shown under the title, such as the name of a partner. The slot isn't shown when `variant="oneworld"`. |
| title    | ui       | `variant !== 'oneworld'` | The product or site name shown next to the logo. The slot isn't shown when `variant="oneworld"`.                   |