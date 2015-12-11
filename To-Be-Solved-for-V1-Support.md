This page keeps a list of fields 

## image cuts

**PROBLEM: need to migrate original cut AND the largest cropped cuts**

There are two major shapes used on mobile app: landscape & gallery. Landscape cut is used in the grid view, while gallery cut is used in details view. Gallery cuts could be auto generated from original cut proportionally based on the device width. Landscape cuts however, is manually generated. So Rover needs to store not only the original cut but the cropped landscape cuts for each image also. 

**definitions about different shapes**

https://github.com/Hearst-Digital/rams-themes-base/blob/develop/filters/images.php

**sample outputs in V1**

https://cosmopolitan.hearst.io/api/v1/articles?visibility=1&all_images=1&get_image_cuts=1&ignore_cache=0&limit=10&order_by=date+desc&_key=nftgzcqgrvh978bjsxbabm3v

## image shortcodes

short codes are embedded in the article body, eg: [image align="left" id="12345"].
need to get the detailed info and store into Rover when migrating.

## top story



## related_videos

## recipe 

## layout_option

## url

