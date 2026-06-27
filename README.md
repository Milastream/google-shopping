[Google Shopping](https://apify.com/canadesk/google-shopping?fpr=data)

💡 Google Shopping results and currency are based on **IP location**! Set your proxy to the desired region.

🛑 The actor will likely fail if you do not use your own cookies! See below.

🌟 For countries with Color-coded pagination, please read section "Limitations".

## Input

- Queries (array)

Returns data for the listed queries (search terms).

Google Shopping does not have traditional filters. Instead, they must be specified in the query itself.

For example:

- No filters: "facial moisturizers"
- With filters: "facial moisturizers under 50ml jar sale between $5 and $100"

- Size: "under 50ml jar"
- Discounted only: "sale"
- Price range: "between $5 and $100"
- Include details (boolean)

- False: Returns items with general information. One request per query.
- True: Also returns details, such as offers, reviews, and more. Two requests per query.
- ISP (boolean)

- False: Returns default items based on the IP location (e.g., proxy region).
- True: Refines results based on the Internet Service Provider used by the IP.
- Cookie (string)

💡 To ensure performance, we recommend setting your own cookie.

You can get it from your browser after visiting any Google Shopping page.

The cookie starts with "NID=" or "__Secure-ENID" or "SOCS=". Export the Header String with ([https://chromewebstore.google.com/detail/get-cookiestxt-locally/cclelndahbckbenkjhflpdbgdldlbecc)[this](https://chromewebstore.google.com/detail/get-cookiestxt-locally/cclelndahbckbenkjhflpdbgdldlbecc)%5Bthis) extension].
- Old engine (boolean)

Set to True if you know the collection will run against the old engine.

See section "Limitations".
- Custom Input (Advanced) (string)

See section "Limitations".
- Delay (integer)

Waiting time between each request and query. Google Shopping is VERY sensitive to scraping.

A random value will be chosen between the minimum and maximum inputs.

For example, if you have 2 queries with a maximum of 10 results, the parameter "Include details" enabled, and a delay of 3 seconds:

`(2 queries * (10 results * 2 requests)) * 3s delay = 120 seconds = 2 minutes`
- Format (select)

"Safe" mode returns each result as soon as it is produced (only when "Include details" is ON), whereas "Full" mode exports all results at the end of the run.

## Example Output

```
{
	"query": "facial moisturizers under 50ml jar sale between $5 and $100",
	"data": {
		"title": "Clinique Moisture Surge 100H Auto-Replenishing Hydrator",
		"url": "https://www.google.com/search?ibp=oshop&q=facial+moisturizers+under+50ml+jar+sale+between+$5+and+$100&prds=catalogid:6765106101917583429,gpcid:11517421853804152154,rds:PC_11517421853804152154|PROD_PC_11517421853804152154,mid:576462491832866118,pvt:hg,isp:true",
		"image": "https://encrypted-tbn3.gstatic.com/shopping?q=tbn:ANd9GcSIFJuWZ_9KoppHK_4Egsujj0RHwT1R4hvJlQ-SCzLbgKpNnJk6NhPlAeGgBy_fN-akwh_ANChORMNYLfv61jdPxgVBLJFDuNX3R2V-szWa7M3Ss-e8uVwlkA",
		"price": 23.5,
		"price_source": null,
		"price_source_curr": null,
		"discounted": true,
		"discount_percent": 50,
		"original_price": 47,
		"lowprice": false,
		"lowprice_price": null,
		"popular": false,
		"preowned": false,
		"seller": "Ulta Beauty",
		"seller_logo": "https://encrypted-tbn1.gstatic.com/favicon-tbn?q=tbn%3AANd9GcTw_IOMaqLrGyGT48e4jpAfSaRiMZtn4PEv4LfXWt9w7lmxj4iJbDRMSJi28fvoGbQJ1NSBMNcp45ZnWE3CNAUIzm7UNLw",
		"more_sellers": true,
		"free_delivery": true,
		"free_delivery_conditions": "Free delivery on $35+",
		"returns": true,
		"returns_conditions": "30-day returns",
		"rating": 4.7,
		"reviews_count": 42000,
		"sponsored": false,
		"details": {
			"title": "Clinique Moisture Surge 100H Auto-Replenishing Hydrator",
			"productName": "Moisture Surge™ 100H Auto-Replenishing Hydrator | Moisturisers",
			"url": "https://www.clinique.co.uk/product/1687/83690/skin-care/moisturisers/moisture-surgetm-100h-auto-replenishing-hydrator",
			"description": "Clinique's Moisture Surge 100 Hour Auto-Replenishing Hydrator is an oil-free gel-cream moisturizer with exclusive aloe bio-ferment and hyaluronic acid penetrates deep into skin's surface - for hydration that goes over 10 layers deep and lasts for 100 hours, even after washing your face.",
			"manufacturer": "Clinique",
			"manufacturer_favicon": "https://encrypted-tbn3.gstatic.com/shopping?q=tbn:ANd9GcR2OhAmKSoPLBewDjeSpkoId_gwp5fmtU2PVEAfwg68I4htSRQIOerT2X2UqxLcWP39SpvuBDZiFVTtG6vTGH6l_Eblp3vopscAiS3P",
			"lowPrice": null,
			"highPrice": null,
			"offers": [
				{
					"productName": "Clinique Moisture Surge 100H Auto-Replenishing Hydrator Oil Free Face Moisturizer With Hyaluronic Acid For All Skin Types | Hydrating + Moisturizing",
					"url": "https://www.amazon.com/Clinique-Moisture-Auto-Replenishing-Hydrator-Moisturizer/dp/B002A97L3I?source=ps-sl-shoppingads-lpcontext&ref_=fplfs&psc=1&smid=ATVPDKIKX0DER&gPromoCode=sns_us_en_5_2023Q4&gQT=1",
					"price": 17,
					"shipping_fee": 6.99,
					"total_price": 26.12,
					"discounted": false,
					"original_price": null,
					"discount_percent": null,
					"seller": "Amazon.com",
					"inStock": true,
					"inStock_conditions": "In stock online",
					"has_free_shipping": false,
					"shipping_conditions": [
						"$6.99 delivery"
					]
				},
				{
					"productName": "Clinique Moisture Surge 100H Auto-Replenishing Hydrator - 50ml | Oil-Free Hydrating Moisturizer for All Skin Types",
					"url": "https://www.clinique.com/product/1687/83690/skincare/moisturizers/moisture-surgetm-100h-auto-replenishing-hydrator?size=1.7oz_/_50ml&gPromoCode=7DAYJan25&gQT=1",
					"price": 47,
					"shipping_fee": 8,
					"total_price": 59.88,
					"discounted": false,
					"original_price": null,
					"discount_percent": null,
					"seller": "Clinique",
					"inStock": true,
					"inStock_conditions": "In stock online",
					"has_free_shipping": true,
					"shipping_conditions": [
						"$8 delivery Jan 15 – 20",
						"Free $50+"
					]
				},
				{
					"productName": "CLINIQUE Mini Moisture Surge 100H Auto-Replenishing Hydrator Gel-Cream Moisturizer with Hyaluronic Acid 0.5 oz/ 15 mL",
					"url": "https://www.sephora.com/product/clinique-mini-moisture-surge-trade-100-hour-auto-replenishing-hydrator-P468818?country_switch=us&lang=en&skuId=2421683&srsltid=AfmBOor9gnE5vFY3rhkF9bfObZwmWXrxQ8XkzACGqzYQxiACBYPp7GC1k3k&gQT=1",
					"price": 17,
					"shipping_fee": 6.95,
					"total_price": 26.11,
					"discounted": false,
					"original_price": null,
					"discount_percent": null,
					"seller": "Sephora",
					"inStock": true,
					"inStock_conditions": "In stock online",
					"has_free_shipping": true,
					"shipping_conditions": [
						"$6.95 delivery Jan 15 – 21",
						"Free $50+"
					]
				}
			],
			"properties": [
				{
					"name": "Active Ingredients",
					"value": "aloe bioferment, hyaluronic acid"
				},
				{
					"name": "Free Of",
					"value": "Fragrance"
				},
				{
					"name": "Contains",
					"value": "Aloe Vera, Hyaluronic Acid"
				},
				...
			],
			"rating": 4.703843116760254,
			"reviews_count": 41684,
			"sponsored": [
				{
					"rating": 5,
					"url": "https://www.productreview.com.au/listings/clinique-moisture-surge-100h-auto-replenishing-hydrator",
					"source": "ProductReview",
					"description": "Clinique Moisture Surge 100H Auto-Replenishing Hydrator (Moisturiser): 5 out of 5 stars from 4 genuine reviews on Australia's largest opinion site ProductReview…",
					"title": "Clinique Moisture Surge 100H Auto-Replenishing Hydrator reviews",
					"favicon": "https://encrypted-tbn0.gstatic.com/faviconV2?url=https://www.productreview.com.au&client=SHOPPING&size=16&type=FAVICON&fallback_opts=TYPE,SIZE,URL"
				},
				...
			],
			"reviews": [
				{
					"title": "",
					"author": "rachel.m",
					"rating": 5,
					"date": "5 months ago",
					"url": "https://customerreviews.google.com/feedback?reviewname=AIe9_BFQN_oBZDfpYoCAqeorXfzuk7pRjG1eiWca8FZOeFQw5n8KGDCgEUpO6RJEu3S54OJAFFUk7b4gNnRHxrHxvrLbrhZh-5Lyvk8qIjFWZ0rueAUEvfYWJjnTV9k3ZsFlHf45bpsd",
					"content": "My grandma tuned me into this stuff when I was just in HS. As a swimmer, it kept the chlorine dryness at bay. I used it through college whenever mom or grandma got it in the free gift. I have since gone through phases with different moisturizers -- having worked in beauty PR for a good chunk of my career I had access to a lot of prestige products that I'd never be able to afford otherwise but I returned to this one for travel in my 30s as I needed something that kept my skin better hydrated for long haul flights, which was just throwing my face into chaos for days every timw and holy wow, it is so good! Easily my top even over pricier prestige moisturizers. The formula is updated to hydrate longer than when I was younger, it feels instantly quenching but silky, light, and not sticky at all. My skin has improved (and it keeps it happy on flights!), I get fewer breakouts, it layers nicely over my serums, and provides a great base for my sunscreen and makeup -- no pilling! My other go-to, a cream moisturizer from a competitor in the same category/price point, pills so much with SPF that I've defaulted using this even though I'm not out of the other. Clinique has a great, generational thing going with this one and thank goodness they have kept it consistent all these years. So worth the cost!!!",
					"profileImage": "https://lh3.googleusercontent.com/shsm/AGYqVK1Sw8jhHKRAdbobkfAY1ut_miagcK8CJhSjEdTHpOAa4fu5hrIBeeOdsAEGymf0LLLfjA=w40-h40-c0x00000000-cc"
				},
				...
			],
			"discussions": [
				{
					"title": "Has anyone tried the ALDI dupe of the Clinique moisture surge moisturiser? : r/SkincareAddictionUK",
					"url": "https://www.reddit.com/r/SkincareAddictionUK/comments/d29gji/has_anyone_tried_the_aldi_dupe_of_the_clinique/",
					"source": "Reddit",
					"source_url": "www.reddit.com",
					"favicon": "https://encrypted-tbn2.gstatic.com/faviconV2?url=https://www.reddit.com&client=SHOPPING&size=16&type=FAVICON&fallback_opts=TYPE,SIZE,URL",
					"channel": "r/SkincareAddictionUK",
					"channel_url": "https://www.reddit.com/r/SkincareAddictionUK/",
					"related_links": [
						{
							"title": "Its amazing hydrates really well and sinks in so quick.",
							"url": "https://www.reddit.com/r/SkincareAddictionUK/comments/d29gji/has_anyone_tried_the_aldi_dupe_of_the_clinique/#:~:text=Its amazing hydrates really well and sinks in so quick."
						},
						{
							"title": "Best Face Moisturizer for Sensitive Skin Dermatologist-Recommended",
							"url": "https://www.reddit.com/r/SkincareAddictionUK/comments/d29gji/has_anyone_tried_the_aldi_dupe_of_the_clinique/#:~:text=Best Face Moisturizer for Sensitive Skin Dermatologist%2DRecommended"
						},
						{
							"title": "Best Non-Comedogenic Moisturizer",
							"url": "https://www.reddit.com/r/SkincareAddictionUK/comments/d29gji/has_anyone_tried_the_aldi_dupe_of_the_clinique/#null"
						}
					],
					"posted_time": "5 years ago"
				},
				{
					"title": "Alternative to Clinique Moisture Surge? — MoneySavingExpert Forum",
					"url": "https://forums.moneysavingexpert.com/discussion/5559376/alternative-to-clinique-moisture-surge",
					"source": "Money Saving Expert",
					"source_url": "forums.moneysavingexpert.com",
					"favicon": "https://encrypted-tbn1.gstatic.com/faviconV2?url=https://forums.moneysavingexpert.com&client=SHOPPING&size=16&type=FAVICON&fallback_opts=TYPE,SIZE,URL",
					"channel": "Health & beauty MoneySaving",
					"channel_url": "https://forums.moneysavingexpert.com/categories/health-beauty-moneysaving",
					"related_links": [
						{
							"title": "I like the gel consistency, and it absorbs really quickly, doesn't leave your face feeling oily or tacky.",
							"url": "https://forums.moneysavingexpert.com/discussion/5559376/alternative-to-clinique-moisture-surge#:~:text=I like the gel consistency%2C and it,leave your face feeling oily or tacky."
						},
						{
							"title": "I adore Cliniques Moisture Surge but do not like the price tag at all.",
							"url": "https://forums.moneysavingexpert.com/discussion/5559376/alternative-to-clinique-moisture-surge#:~:text=I adore Cliniques Moisture Surge but do not like the price tag at all."
						},
						{
							"title": "It doesn't leave your skin oily and it is easy to apply.",
							"url": "https://forums.moneysavingexpert.com/discussion/5559376/alternative-to-clinique-moisture-surge#:~:text=It doesn't leave your skin oily and it is easy to apply."
						}
					],
					"posted_time": "8 years ago"
				},
				...
			],
			"images": [
				"https://encrypted-tbn3.gstatic.com/shopping?q=tbn:ANd9GcRwVSGMTO-A3BijrJhqOTPtIJSH-vh_Z6Q1lmefuTLPEdkND5fI1w0z7bsUYQ5VCqNyNn_eaUikavHuZTGINZggeK5fNtZCFwpCgo5VJOqyTr_0lGwHA_bEaNQ",
				"https://encrypted-tbn3.gstatic.com/shopping?q=tbn:ANd9GcQCXqsqMFhOFFGI85pq9BOLH74puWbfDMSp60ndx4yRv_DHr3F3S8O_NqGD7uQyNjs0BZd6oqlmtIjGD_GqKIJ88lkSsr-MszuD4Mc0alzIELwfb9ufdMFXhA"
			],
			"videos": [
				{
					"title": "Clinique Moisture Surge 100H Hydrator Review",
					"duration": "0:40",
					"thumbnail": "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSXGu9T_WA90PUoIpfU6JC_tI_VIyGR6l5gt2xaWr1DtWA2-g&s",
					"platform": "TikTok",
					"author": "menaadubea",
					"url": "https://www.tiktok.com/@menaadubea/video/7366285210347982123"
				},
				{
					"title": "Clinique Moisture Surge 100h Auto-replenishing Hydrator Review ...",
					"duration": "10:00",
					"thumbnail": "https://i.ytimg.com/vi/Oo9fmQR8q_Y/mqdefault.jpg?sqp=-oaymwEGCMACELQB&rs=AMzJL3mG-7fJObVlJkHSAwP5Jo0QfxAHgg",
					"platform": "YouTube",
					"author": "Ashwini Megur",
					"url": "https://m.youtube.com/watch?v=Oo9fmQR8q_Y"
				},
				...
			],
			"also_search": [
				{
					"searchUrl": "https://www.google.com/search?udm=28&q=clinique+facial+moisturizers&cs=1",
					"searchTerms": "clinique facial moisturizers"
				},
				{
					"searchUrl": "https://www.google.com/search?udm=28&q=clinique+travel+toiletries+on+sale&cs=1",
					"searchTerms": "clinique travel toiletries on sale"
				},
				...
			],
			"imageDocid": null,
			"productid": "11517421853804152154",
		}
	}
}
```

## Limitations

🛑 Color-coded pagination runs on a different (legacy) Google engine. You cannot use filters in the search terms.

For filters, use the "Custom Input" instead. mr:1 is required at the beginning, and all values are separated by a comma (,). For example:

```
"mr:1,price:1,ppr_min:800,ppr_max:2500,avg_rating:400,free_return:1"
```

- mr:1,price:1,ppr_min:5,ppr_max:25

"mr:1" and "price:1" enable the price filter, ",ppr_min:xxx" sets the minimum price, and "ppr_max:xxx" sets the maximum.
- avg_rating:400

Sets the minimum rating. Allowed values: 400 or 300 or 200 or 100.
- free_return:1

Only free returns.
- ship:1

Only free deliveries.
- shipspeed:3

Only deliveries within 1-3 days.
- new:1

Only new products. Allowed values: 1 or 3 (used).
- sales:1

Only products on sale.
- p_ord:rv,vw:d

Sorted by reviews. Allowed values: rv,vw:d or p,vw:d (price asc.) or pd,vw:d (price desc.).

Leave empty or remove values to deactivate filters. The actor does not validate the custom input.

Results are also formatted differently, with less data available:

```
{
	"query": "switch",
	"data": [
		{
			"title": "Mercusys MS108G 8 Port Gigabit Desktop Switch",
			"url": "https://www.google.com/shopping/product/10329032662162019675?q=switch&sca_esv=abadf5658788ee4f&hl=en&biw=2058&bih=748&dpr=1.65&ucbcb=1&prds=epd:3130127464500391076,oid:3130127464500391076,pid:11372205559478914687&liteui=1&sa=X&ved=0ahUKEwjNgbKsnvGKAxVaK_sDHZrPJLMQ2SsIeg",
			"image": "https://encrypted-tbn3.gstatic.com/shopping?q=tbn:ANd9GcShV4DksN8UP8dClS1WSh2-6DbmSH1ZAuOEYF5-ntUnms5Zh-sdPMYZW-Riy-QC2gp2sCwwStrR025RCCaV5vh9GjwV669DuqVii28ilYWv_5tWXiEwzQ&usqp=CAE",
			"price": 12.99,
			"seller": "Screwfix.com",
			"seller_offer_url": "https://www.screwfix.com/p/tp-link-mercusys-ms108g-8-port-desktop-network-switch-black/507RN%3Fsrsltid%3DAfmBOooXWo7al46jHXEo4tf77Y9shcX7cE4jModThSgHPsxIctwJAFKU0Bc&rct=j&q=&esrc=s&opi=95576897&sa=U&ved=0ahUKEwjNgbKsnvGKAxVaK_sDHZrPJLMQsDwIeQ&usg=AOvVaw1VDni11Oa_-ROnBsJNKaqP",
			"more_sellers": true,
			"free_delivery": false,
			"delivery_conditions": "+£5.00 delivery",
			"rating": 5,
			"reviews_count": 1680,
			"details": {
				"title": "Mercusys MS108G 8 Port Gigabit Desktop Switch",
				"productName": "Mercusys MS108G 8 Port Gigabit Desktop Switch",
				"url": "/url",
				"description": "Expand Ethernet Network with Gigabit Ports Quickly expand your wired network with eight 10/100/1000Mbps Ethernet ports 10 times faster than regular 10/100 Mbps Ethernet ports. MS108G is flexible and fully compatible with 4K Ultra HD TVs, computers, printers, IP cameras, games ...",
				"variants": [
					"8-Port",
					"8-Port / 8-Port 10"
				],
				"offers": [
					{
						"productName": "Mercusys MS108G 8 Port Gigabit Desktop Switch",
						"url": "https://www.screwfix.com/p/tp-link-mercusys-ms108g-8-port-desktop-network-switch-black/507RN",
						"price": 12.99,
						"discounted": true,
						"original_price": 14.98,
						"discount_percent": 13,
						"seller": "Screwfix.com",
						"has_free_shipping": false
					},
					{
						"productName": "Mercusys MS108G 8 Port Gigabit Desktop Switch",
						"url": "https://www.google.com/shopping/product/10329032662162019675?q=switch&sca_esv=abadf5658788ee4f&hl=en&biw=2058&bih=748&dpr=1.65&ucbcb=1&prds=epd:3130127464500391076,oid:3130127464500391076,pid:11372205559478914687&liteui=1&sa=X&ved=0ahUKEwjNgbKsnvGKAxVaK_sDHZrPJLMQ2SsIeg",
						"price": 12.99,
						"discounted": null,
						"original_price": null,
						"discount_percent": null,
						"seller": "Screwfix.com",
						"has_free_shipping": false,
						"entry93": null
					},
					{
						"productName": "Mercusys MS108G 8 Port Gigabit Desktop Switch",
						"url": "https://www.amazon.co.uk/MERCUSYS-MS108G-8-Port-1000Mbps-Desktop/dp/B086TNK58S",
						"price": 13.49,
						"discounted": true,
						"original_price": 14.99,
						"discount_percent": 10,
						"seller": "Amazon.co.uk",
						"has_free_shipping": false
					}
				],
				"rating": 4.89,
				"reviews_count": 1680,
				"reviews": [
					"performs well",
					"well made",
					"easy to set up",
					"compact",
					"fast",
					"easy to use"
				],
				"images": [
					"https://encrypted-tbn3.gstatic.com/shopping?q=tbn:ANd9GcRVUJyPwdZLtIF1yf-qJ3Rdc92vufRdiddJW-BiZiBzbBkTlZcdi8OenBjo8KAAXVO6MXW4x0vWZM8n76VdaWtlKMWgT0rxPt3_XL-O5LaS6aDObduJpFV0&usqp=CAY",
					"https://encrypted-tbn1.gstatic.com/shopping?q=tbn:ANd9GcSr-a_QDd86G6i9_0IK49HuO4joYBg6kGq1Yen1F6q7HGli5mu-bCKXnpQZVF2GyV9G_Gtp_x-1imtNNB8l7rrLPI83sz2D0lIiuB0eTw2V-hNQJz_obGD2QDzN&usqp=CAY",
					"https://encrypted-tbn1.gstatic.com/shopping?q=tbn:ANd9GcS1kmHYPw7JjYCEO7vikUM8uCIG9FEPbChNvDXMUkapyLY239MjyjQr2cPlTLrALV_SOyzDHrpA1lTRU3zc1nAAjH3UQxeMexfAJQGuO7ezptY1czD-PXKxyg&usqp=CAY",
					"https://encrypted-tbn1.gstatic.com/shopping?q=tbn:ANd9GcRZh66XSbOcXkWiMScep0-ETEuTMqS8ESo8jUEZJVqXBonD7QFs-Vw9aChu1RipdY1Of3PuAQZSShslTOrFjUaIsNR-DEQOtZluJYAJPipITdcNShL1dg7CkA&usqp=CAY",
					"https://encrypted-tbn3.gstatic.com/shopping?q=tbn:ANd9GcSKtVbUoJB3YAsoZjUterFstbaUSRMCz0_4RGgs8pZiJBe_FVY3KqkI6oIC82xTuS7clLCnH3r0gUPNhu9c_WR4IFWJK1agVxE0Y52h4cY2&usqp=CAY",
					"https://encrypted-tbn2.gstatic.com/shopping?q=tbn:ANd9GcSK4k7LwCKSjmncqdLZS5hdpUgeXInMw10xh3OOuWKp0XJ6LF28mNbiqIeXG_kBlJRzNfQHYx5nQRpVHk2_HL1hsL7fzRklVI438P5-rJUHjGz-yIqEWjcExM9Z&usqp=CAY",
					"https://encrypted-tbn2.gstatic.com/shopping?q=tbn:ANd9GcQgkB1KxSxDapkuM2ifgSTABzdmzjvG1E6EsrXSE_be_QBahCWGDOqMf8w6PeED1eEPd9dJpX4esY_-GZh7IDcwOBonlmTzrA&usqp=CAY"
				]
			}
		}
	]
}
```

## Support

You MUST use a strong proxy, your own cookie and set a reasonable waiting time between requests!

Open a new issue for bugs or feature requests. Please share the run URL.

Cheers!