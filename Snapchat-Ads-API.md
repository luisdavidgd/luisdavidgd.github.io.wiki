# Table of Contents
1. [Example](#example)
2. [Example2](#atributes)
3. [Third Example](#third-example)

## Example
## Example2
## Third Example

# Ads
Ad is a light weight entity that contains all the information needed to display the ad. It also contains a third party measurement URL if needed.
## Atributes
### Atributes
| Attribute            | Description                         | Required  | Possible Values                                                                                                                                                                   |
|----------------------|-------------------------------------|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ad_squad_id          | Ad Squad ID                         | R         |                                                                                                                                                                                   |
| creative_id          | Creative ID                         | R         |                                                                                                                                                                                   |
| name                 | Ad name                             | R         |                                                                                                                                                                                   |
| review_status        | Ad Review Status                    | READ ONLY | PENDING, APPROVED, REJECTED                                                                                                                                                       |
| review_status_reason | List of Ad Review Rejection Reasons | READ ONLY | if rejected, list of reasons                                                                                                                                                      |
| status               | Ad status                           | R         | ACTIVE, PAUSED                                                                                                                                                                    |
| type                 | Ad type                             | R         | SNAP_AD, LONGFORM_VIDEO, APP_INSTALL, REMOTE_WEBPAGE, DEEP_LINK, STORY, AD_TO_LENS, LENS*, LENS_REMOTE_WEBPAGE, LENS_APP_INSTALL, LENS_DEEP_LINK, LENS_LONGFORM_VIDEO, COLLECTION |

## Create an Ad
This endpoint creates an Ad within an Ad Squad.
### HTTP Request
``` bash
POST https://adsapi.snapchat.com/v1/adsquads/{ad_squad_id}/ads
```
### Parameters
| Parameter   | Default | Description |
|-------------|---------|-------------|
| ad_squad_id |         | Ad Squad ID |

