This page keeps a list of fields 

## image cuts

sample outputs for an article: https://cosmopolitan.hearst.io/api/v1/articles?visibility=1&all_images=1&get_image_cuts=1&ignore_cache=0&limit=10&order_by=date+desc&_key=nftgzcqgrvh978bjsxbabm3v

definitions about different shapes: https://github.com/Hearst-Digital/rams-themes-base/blob/develop/filters/images.php

major shapes used on mobile: landscape, gallery. Landscape cut is used in the grid view, while gallery cut is used in details view. Gallery cuts could be auto generated from original cut proportionally based on the device width. Landscape cuts however, is manually generated. 

So Rover needs to store the original cut and the largest landscape cuts for each image. 

## image shortcodes

For /articles endpoint, we also need to store the inline images in Rover, eg: [image align="left" id="12345"]


## top story

## related_videos

## recipe 

## layout_option

## url

