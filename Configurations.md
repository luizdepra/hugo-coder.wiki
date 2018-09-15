# Configurations

## Theme Parameters

These are the basic parameters used by `hugo-coder` theme.

| Configuration  | Type   | Required | Description                              | Example                         | 
| -------------- | ------ | -------- | ---------------------------------------- | ------------------------------- |
| author         | string | Yes      | Author name.                             | `"John Doe"`                    |
| info           | string | Yes      | An headline, job title or similar.       | `"Full Stack Developer"`        |
| description    | string | Yes      | Description of the site.                 | `"John Doe's personal website"` |
| keywords       | string | Yes      | Site keywords.                           | `"blog,developer,personal"`     |
| avatarurl      | string | No       | Photo of the author.                     | `"images/avatar.jpg"`           |
| footercontent  | string | No       | Extra text shown in the footer section.  | `"Hi, I'm a footer message!"`   |
| hideCredits    | bool   | No       | If active, hide the footer credits.      | `true` or `false`               | 
| hideCopyright  | bool   | No       | If active, hide the footer copyright.    | `true` or `false`               |
| rtl            | bool   | No       | Enable the Right To Left mode.           | `true` or `false`               |
| custom_css     | list   | No       | Add extra CSS files to the website.      | `["css/extra-style.css"]`       |

### Social Icons Configuration

Social Icons are optional, but to use them you will need to set all their parameters.

| Configuration  | Type   | Required | Description                              | Example                         | 
| -------------- | ------ | -------- | ---------------------------------------- | ------------------------------- |
| name           | string | Yes      | Icon name.                               | `"Github"`                      |
| icon           | string | Yes      | FontAwesome icon classes.                | `"fab fa-github"`               |
| weight         | int    | Yes      | Icon order.                              | `1`                             |
| url            | string | Yes      | URL to redirect.                         | `"https://github.com/johndoe/"` |

### Menu Configurations

## Other Configurations

## Complete Example
