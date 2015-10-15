Here's another batch of questions to guide your research on the Etsy API. Chances are high that you'll get asked these questions in class tomorrow or that you'll need them for your homework.

What Resource in the API represents...
an individual product?
a group or collection of products?
images associated with a product?
sizes and colors for a product?
What actions and endpoints exist for each of these Resources?
What parameters do each endpoint require or accept?
What fields are returned for each Resource, specifically:
an individual product?
a group or collection of products?
What additional fields can be requested for each?

* For the product list (category) page what data is needed from...
  * the `Listing` resource?
  * the `ListingImage` resource?
  * the `Variations_*` resources?
  * the `Category` resource?
  * the `Shop` resource?
* On the product detail page what data is needed from...
  * the `Listing` resource?
  * the `ListingImage` resource?
  * the `Variations_*` resources?
  * the `Category` resource?
  * the `Shop` resource?
* Identified for each:
  * API endpoint
  * required query params
  * additional params needed (`fields`, `includes`)
  * sample data returned

#Listing Resource 
* listing states
* Category
* Marketplace Attributes (fields

sample data returned 

endpoint: https://openapi.etsy.com/v2/listings/211686437/?api_key=fwhxbky5ks8wcmn7v9yytv9p
{
  "count": 50100,
  "results": [
    {
      "listing_id": 211686437,
      "state": "active",
      "user_id": 7849300,
      "category_id": 69170137,
      "title": "Everything is sweeter in Nanas Kitchen - Machine Embroidery Design - 7 Sizes",
      "description": "This listing is for the saying: Everything is sweeter in Nanas Kitchen\r\n\r\nYou will receive this design in 7 Sizes. The sizes Included are in a satin stitch.\r\n\r\n4x4 - Fits in 4x4 Hoop\r\n5x5\r\n5x6\r\n5x7 - Fits in 5x7 Hoop\r\n6x6\r\n7x5 - Fits in 5x7 Hoop\r\n7x6\r\n\r\nHere is the information that I need from you when ordering:\r\n\r\n1. What format you need - Ex: DST, EXP, HUS, JEF, PES, SEW, VIP, VP3 or XXX.\r\nAll fonts/designs will be emailed to you within 24 hours (to the email provided in Etsy) unless otherwise stated in the notes to seller. If the item is an instant download then the file will not be emailed to you unless you send me a convo or list it in the notes at check out. You must download the design through your Etsy account. If you need EXP, SEW, VIP or VP3 please leave me a note to email that format to you as those formats are not available for instant download.\r\n\r\n2. If you purchase 2 Embroidery Designs OR 2 Appliques, you get 1 FREE (of equal or lesser value only) (Fonts are NOT part of the Embroidery Design or Applique Buy 2 Get 1 Free Special). You must purchase from the 2 Sections (Embroidery Designs OR Appliques) to get a free Embroidery Design or Applique FREE. Please be sure to give me the name of the free design you would like in the notes section when checking out. - DO NOT PURCHASE THE FREE DESIGN. I do not give refunds if you purchase the free design, I will only send you one for free for purchasing the 2.\r\n\r\nThese fonts/designs are digitized and intended for machine embroidery only. You MUST have an embroidery machine to print this design. There are no refunds for purchasing this design.\r\nIf you are wanting to merge designs you will need a software that allows you to do that.\r\n\r\nI work hard to create these designs for you to enjoy. There is no sharing, copying or selling my designs/fonts. I look forward to creating many more fonts and designs for you! :) \r\n\r\nThanks for looking and happy stitching!",
      "creation_tsz": 1444873587,
      "ending_tsz": 1455504387,
      "original_creation_tsz": 1416326099,
      "last_modified_tsz": 1444873587,
      "price": "3.99",
      "currency_code": "USD",
      "quantity": 41,
      "tags": [
        "embroidery",
        "machine",
        "design",
        "personalized",
        "jumbo",
        "Nana",
        "kitchen",
        "kids",
        "mom",
        "MiMi",
        "everything",
        "sweeter",
        "grandma"
      ],
      "category_path": [
        "Patterns",
        "Embroidery",
        "Machine Embroidery"
      ],
      "category_path_ids": [
        68887486,
        69152485,
        69170137
      ],
      "materials": [],
      "shop_section_id": 8049306,
      "featured_rank": null,
      "state_tsz": 1433923929,
      "url": "https://www.etsy.com/listing/211686437/everything-is-sweeter-in-nanas-kitchen?utm_source=blm&utm_medium=api&utm_campaign=api",
      "views": 106,
      "num_favorers": 32,
      "shipping_template_id": null,
      "processing_min": null,
      "processing_max": null,
      "who_made": "i_did",
      "is_supply": "false",
      "when_made": "2010_2015",
      "item_weight": null,
      "item_weight_units": null,
      "item_length": null,
      "item_width": null,
      "item_height": null,
      "item_dimensions_unit": null,
      "is_private": false,
      "recipient": "unisex_adults",
      "occasion": null,
      "style": null,
      "non_taxable": false,
      "is_customizable": false,
      "is_digital": true,
      "file_data": "5 ZIP",
      "language": "en-US",
      "has_variations": false,
      "suggested_taxonomy_id": 729,
      "taxonomy_path": [
        "Craft Supplies & Tools",
        "Patterns & Tutorials"
      ],

* the `ListingImage` resource?

+ Fields
+ Associations
+ Methods

sample data returned 

{
  "count": 1,
  "results": [
    {
      "listing_image_id": 684549665,
      "hex_code": "DBB8B6",
      "red": 219,
      "green": 184,
      "blue": 182,
      "hue": 3,
      "saturation": 16,
      "brightness": 85,
      "is_black_and_white": false,
      "creation_tsz": 1416326099,
      "listing_id": 211686437,
      "rank": 1,
      "url_75x75": "https://img1.etsystatic.com/045/0/6279081/il_75x75.684549665_fkw9.jpg",
      "url_170x135": "https://img1.etsystatic.com/045/0/6279081/il_170x135.684549665_fkw9.jpg",
      "url_570xN": "https://img1.etsystatic.com/045/0/6279081/il_570xN.684549665_fkw9.jpg",
      "url_fullxfull": "https://img1.etsystatic.com/045/0/6279081/il_fullxfull.684549665_fkw9.jpg",
      "full_height": 724,
      "full_width": 1120
    }
  ],
  "params": {
    "listing_id": "211686437"
  },
  "type": "ListingImage",
  "pagination": {}
}
  * the `Variations_*` resources?



+ associations

+ methods
  * the `Category` resource?


+ no associations

+ methods
  * the `Shop` resource?
api endpoint - https://openapi.etsy.com/v2/shops/?api_key=fwhxbky5ks8wcmn7v9yytv9p

+ fields
+ associations 
+ methods

