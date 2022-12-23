![Umi Prompting Guide](https://i.imgur.com/WZNSiEP.png)

As of Update 0.3, Umi AI now has a tagging system that allows the user to prompt piecemeal-style random characters, settings, and scenes. These tags might seem overwhelming to get into, but once you understand them, you won't be able to live without them. In future updates, the tags will become much more versatile and more filled out. This will lead to fantastic results for randomized prompt connoisseurs.

But first, let's start by defining some terms.

When you type in words to form a prompt, I will be referring to those as Prompt Keywords, or, just Keywords. An example of Keywords would be:

`Masterpiece, best quality (Style of Terminator:1.2), cowboy shot, no crop, (mechanical parts, Man-Machine, Cyborg, cybernetic:0.7), 1boy, aged face, 50 year old male, mature male, adult male, large body, (dark skinned male, black skin, brown skin, dark skin:1.2), military outfit, red eyes`

The above prompt was my attempt at making a Terminator. Still WIP, but I digress. Every term used there is a 'final keyword insertion,' the end result that goes into a prompt to tell the AI what to make.

What Umi AI can now do is create randomizable Tags which choose random Keywords, and you can call these Keywords dynamically. Let me give you an example:

`SFW, 1girl, solo focus, full body, __Art Styles__, <[Camera Angle]>, <[Emotions]>,  <[Pose][--Locations]>, <[Location][--Pose]>, <[Torso][--Sexywear][--Tails]>, <[Waist][--Sexywear]>, <[Age][Female][Adult]>, <[RandHair]>`

The above prompt is, essentially, the <[RandGirl]> prompt I currently have baked into Umi AI. It is the sort of thing you can do now which you could not do prior to v0.3 and is what today's post is all about.

Here are what those tags mean, in order of appearance:
<details>
 <summary>CLICK TO EXPAND THIS SPOILER!</summary>
 <ul>
 <li><code>__Art Styles__</code> = This is a legacy Wildcard which will eventually be converted to a YAML prompt, at which point you will call it with `<[Art Styles]>` instead. For now though, it inserts a random Art Style into the final prompt.</li>
 <li><code><[Camera Angle]></code> = This picks a random Keyword with the Camera Angles Tag assigned to it. You might get Full Body, Portrait, Cowboy Shot, and so on.</li>
 <li><code><[Emotions]></code> = This gives a character a random emotion. These can be positive, neutral, or negative, like a happy smile, a pensive expression, or sadness/anger.</li>
 <li><code><[Pose][--Location]></code> = This gives the character a random pose. Its going to be either a 'specific' pose like a 'Jojo Pose' or a 'Cat Paw' pose, or it will be a mixture of arm and leg positioning, such as 'On Knees' and 'Arms Crossed.' Note that this tag excludes Locations for a reason I'll get into later.</li>
 <li><code><[Location][--Pose]></code> = This puts the character inside a randomized location. For example, a Castle, a Courtyard, the Big City, New York, a Farm, and so on. Note that this tag excludes Poses for a reason I'll get into later.<</li>
 <li><code><[Torso][--Sexywear]></code> = This gives the character one random piece of clothing on their Torso. This could be a shirt, a blouse, a sweater, a bra, whatever. This is a SFW RandGirl prompt, so it excludes 'Sexywear' like Lingerie or fetish outfits.</li>
 <li><code><[Waist][--Sexywear][--Tails]></code> = This gives the character one random piece of clothing on their Waist. This could be a pair of shorts, pants, a skirt, panties, whatever. This is a SFW RandGirl prompt, so it excludes 'Sexywear' like Lingerie or fetish outfits. I also excluded Tails because you tend to get those annoyingly often. I might change how they work in a future update.</li>
 <li><code><[Age][Female][Adult]></code> = This gives the character physical parameters befitting a certain age. In this case, I've set it to the middle option, adult. Note that AI is VERY biased, so even though there are three options (Young, Adult, and Old) you mostly only get either lolis with Young, or young women with Adult. Even when using the Old tag you don't tend to get old women, and that's a shame.</li>
 <li><code><[RandHair]></code> = This is actually a shortcut tag that assigns the random parameters of `<[Hair Style]>`, `<[Hair Length]>`, and `<[Hair Color Types]>`, the last of which also picks one or more random `<[Hair Color]>`</li>
 </ul>
</details>
...................................

When you write a prompt with randomized Umi Tags, it will substitute keywords for each tag you have picked. For example, this prompt...

`SFW, 1girl, solo focus, full body, __Art Styles__, <[Camera Angle]>, <[Emotions]>, <[Pose][--Location]>, <[Location][--Pose]>, <[Torso][--Sexywear]>, <[Waist][--Sexywear]>, <[Age][Female][Adult]>, <[RandHair]>`

It COULD spit out...

`SFW, 1girl, solo focus, full body, Boujee aesthetic, Portrait, No Crop, Looking At Viewer, Excited, Open mouth, Dancing, Infirmary, Camisole with open front, Bloomers, 1Girl, Teenager, Mature Female, Big Hair, Braided Bun, Multicolored Hair, Brown Hair, Orange Hair`

Or...

`SFW, 1girl, solo focus, full body, Gyaru aesthetic, POV, No Crop, Looking At Viewer, Excited, Open mouth, Butterfly Pose, Tunnel, Revealing Aprons, Deer Tail, 1Girl, Adult Woman, Mature, Medium Hair, Double Bun, Split-color Hair, Purple Hair, Pink Hair`

By using <[Tags]>, you can add a degree of randomization that will vary up your prompts in interesting ways. This guide is all about teaching you how to master this power.

![enter image description here](https://i.imgur.com/eGKgSTE.png)

There are a lot of ways I could cover the <[Tags]> for Umi AI. I think the simplest way will be to start by linking you to the YAML Tags List. This is a master file that will be updated whenever the Github itself gets updated.

# [Yaml Tags List.](https://github.com/Klokinator/UnivAICharGen/blob/master/wildcards/Yaml%20Tags.txt)

This list will be much more useful once Autocompleted Tags are in Umi, and they will be soon. Perhaps by the time you read this guide, they'll have been in for days, weeks, or even months. With an Autocompleted Tag, you'll be able to quickly string together tags that usually appear together.

For now, let's list off the 'types' of tags that appear in the file above. Listing every single tag and describing it would take forever, and it will be outdated sooner rather than later, as I continue to add content into Umi.

...................................

First we have the Gender and Rating categories. These are largely meta categories that stretch across many different types of tags.
<details><summary>CLICK TO EXPAND THIS SPOILER!</summary>

First, the five genders. These tags apply to Clothing Types, to Sex Prompts, and to anything that might be gendered. Unisex through Male are generally for clothing, while Futanari/Femboy are more for body types, or specific presets. Note that for the last two, there are many more prompts to come but at the moment, they are rarely used.

 - Unisex (Clothing with this tag can be for men or women.)

 - Female (Traditionally female clothing, like bras and panties and skirts.)

 - Male (Traditionally male clothing. Note that in society, most women can publicly wear men's clothing, but the opposite is often not true. Therefore this tag will have the fewest entries in general.)

 - Futanari (Only used for specific sex prompts that generate female characters with penises)

 - Femboy (Only used for specific sex prompts that generate male characters with feminine traits/appearances)

Next are the Rating tags. They are a bit vague, but as I've described above, each one has a specific purpose. In the future I may consolidate them, or make them apply to more things. Note that there is significant overlap with the Modest, Sexywear, and Fetishwear tags I later came to use.

 - Accu-Rating (This tag means that if you generate a SFW or NSFW article of clothing, it will always show a level of skin appropriate for the rating you've chosen. If you use SFW, the clothing will cover the body. If you do NSFW, the opposite will be true.)

 - Random (This tag is one I will probably phase out by deleting any keywords that have it. It generally means that if you generate that Keyword, the clothing style will be all over the place. You might get a dress, or pants, or even a hat. The AI simply doesn't know what that piece of clothing actually is.

 - Streamer (I made this for a friend of mine. If you generate clothing with this tag and use SFW, the clothing will ALWAYS cover up the skin and not be too sus for Youtube.)

 - SFW (This is for individual pieces of clothing. This piece of clothing always generates SFW. Not often used.)

 - NSFW (This is for individual pieces of clothing. This piece of clothing always generates NSFW. Not often used.)

 - HighSFW (This is for fullbody articles of clothing. This particular one will always cover up the entire body and be quite modest.)

 - MedSFW (This is for fullbody articles of clothing. This particular one will usually cover up most of the body but you can expect to see cleavage, hips, etc. Still pretty SFW.)

 - LowSFW (This is for fullbody articles of clothing. This particular one is intended only for lingerie and bikinis. Items with this tag will expose a lot of skin, but still cover up the private bits.)

 - LowNSFW (This is for fullbody articles of clothing. This particular one will cover up most of the body, but the genitals will usually be exposed, such as with Breastless clothing.)

 - MedNSFW (This is for fullbody articles of clothing. This particular one is reserves for fetish outfits that are inherently sexual and leave the body exposed. BDSM outfits are one such example.)

 - HighNSFW (This just means total nudity. Rarely used. Some pieces of clothing will generate with scraps of clothing, but will often just display nothing at all.)

Speaking of which:

 - Form-Fitting

 - Skintight

 - Transparent

 - Open Front

 - Cleavage Cutout

 - Cleavage

 - Deep-V

 - Sideboob

 - Underboob

 - Breasts Hanging

 - Exposed Upper

 - Exposed Lower

 - Visible Belly

These tags describe different states clothing can be in. Most useful for excluding states you don't want to see. Maybe you want clothing that exposes the navel, but the boobs aren't visible? Try `<[Fullbody][Exposed Belly][--Exposed Upper]>`

Will you get a result? I don't know! Maybe! (Autocomplete will make this much simpler to find out)
</details>
...................................

The following tags are all related to [Meta.yaml](https://github.com/Klokinator/UnivAICharGen/blob/master/wildcards/Meta.yaml).
<details><summary>CLICK TO EXPAND THIS SPOILER!</summary>

 - Meta (Only include this tag to ensure you don't accidentally pick some Preset with one of the tags below. Maybe a Preset that has the Location tag? Could happen)

 - Camera Angle (Assigns a random camera angle, like POV, Cowboy Shot, Full Body, etc))

 - Emotions (Gives a random emotion, like being happy, sad, etc.)

 - Positive (Use in tandem with <[Emotions]> to make the character lean toward happiness. Use [--NSFW] to exclude the Ahegao expression.)

 - Neutral (Use in tandem with <[Emotions]> to make the character lean toward neutrality.)

 - Negative (Use in tandem with <[Emotions]> to make the character lean toward sadness, anger, etc.)

 - Pose (Picks a random pose for the character)

 - Location (Picks a random location for the scene)

Note that there are some Locations that include Poses. Because of this, you often want to do either:

`<[Location]>`

OR

`<[Location][--Pose]>, <[Pose][--Location]>`

The former will pick something like:

`{Against|beside} Chain-link Fence In Alley`

The latter will give you:

`Arms Up, {Standing|kneeling|leaning|squatting|crossed Legs|on Knees},` AND `Classroom`
</details>
...................................

Next, we have the Body Attribute Tags. These almost all refer to Body.yaml but there may be overlap with Presets.yaml
<details><summary>CLICK TO EXPAND THIS SPOILER!</summary>

 - Body Attribute (Add this to ensure you're picking an attribute for the character))

 - Age (Using only this sets a random age for the character. If you do not specify a gender, like [Male], it will be a random gender.)

 - Young (Include this with Age to make the character young. Include a gender to lean toward either lolis or shotas.)

 - Adult (Include this with Age to make the character a teenager to adult. Include a gender to lean toward teenage and adult men/women.)

 - Old (Include this with Age to make the character older. Note that AI is extremely biased against old characters. This really make them look 40, tops. Trying to make grandmothers or grandfathers is nearly impossible.)

 - Body Mass (Picks a random body type, like scrawny, muscular, fit, tall, short, etc. Expect improvements to this in the future.)

 - Skin Color (Picks a random skin color. Will be expanded in the future to allow for specifying human skin colors or more exotic ones from the rainbow. Right now, it's both.)

 - Hair Style (Picks a random hairstyle. In the future, you will be able to specify gendered cuts. For now, they're all unisex.)

 - Hair Length (Picks a random hair length.)

 - Hair Color Types (Hair can be colored in many different ways. Two-tone, colored tips, etc. This picks a style, then applies one or more colors based on the style. If you include this, do not include [Hair Color] as it's auto-added)

 - Hair Color (Picks one random hair color. Only include if you did not use [Hair Color Styles].)

 - Demi Ears (Gives a random set of fantasy ears. These are NOT headwear, like cat ears atop the head. These replace the actual human ears. Not much variety here, mostly just elf and demon ears.)

 - Eye Type

 - Eye Color

 - Facial Decorations (Gives a blush, freckles, something random)

 - Tattoos (Can put a variety of tattoos on the body)

 - Breast Size (Gives a random breast size. Can be specified with the modifiers below. NOTE: Women with specified breast sizes can remain SFW, but the same is not true of males. Blame the AI.)

 - Penis Size (Gives a random penis size. Can be specified with the modifiers below. NOTE: Male characters you assign a penis size will heavily gen pantsless.)

 - Small (Makes penises/breasts either nonexistent or very small)

 - Average (Average sized)

 - Large (A healthy large size)

 - Giant (Usually a ridiculous size beyond belief, absolutely comical)

Note: The tag <[RandHair]> can be substituted for all the Hair tags listed above. It will automatically pick a random hair style, length, and color type. Also expect me to add more shorthand tags like RandHair in the future.
</details>
...................................

Next we have the Formality tags. There is a good bit of overlap here with the Ratings tags for SFW/NSFW. I need to do a lot of work to clean it all up.
<details><summary>CLICK TO EXPAND THIS SPOILER!</summary>

 - Daywear (Sundresses, things you're wear in the summer)

 - Eveningwear (Sexy clothing for a night on the town, like cocktail dresses)

 - Nightwear (Negligees, lingerie, bedroomwear)

 - Modest (Basically the HighSFW tag.)

 - Sexywear (Basically the LowSFW and LowNSFW tags combined.)

 - Erotic (BDSM outfits, essentially MedNSFW.)

 - Swimwear (Heavy overlap with Beachwear. Might remove Beachwear entirely. Mostly meant for swimming trunks.)

 - Beachwear (Most useful for things like Scuba equipment or things specifically for the SEA and not a traditional swimming pool.)

 - Sports (Jerseys, clothing for ballgames, etc)

 - Athletic (Muscle shirts, stuff like that)

 - Athleisure (Sports bras fit under this category. The last several tags all need more definitions or to get merged.)

 - Casual (Clothes you could wear around the house or out and about.)

 - Informal (Informal occasions are essentially like special company dinners. Overlap with Eveningwear.)

 - Formal (The next four tags are all for things like business suits and whatnot. Need some editing.)

 - Professional

 - Functional

 - Occupation

 - Business

 - Winterwear (Coats, jackets, parkas, other heavy clothing items.)

Note that clothing tags are VERY work in progress. I have a lot of tasks I need to do to clean them up.
</details>
...................................

This next section is very important. This is the TRUE core of the clothing tags system. I devised this to allow for true Character Creation using slots on the body. Every body slot I could think of should be represented like you would see in a MMO character creator.
<details><summary>CLICK TO EXPAND THIS SPOILER!</summary>

 - Fullbody (This tag is for fullbody OUTFITS. Fireman Uniform, Clown Costume, Maid Outfit, etc. This one does not mix well with the Torso or Waist slots.)

 - Halo (This is the 'above the head' slot, which afaik, is only for angel halos. Just do <[Halo]> if you want an angel halo on your character. More styles will come in the future.)

 - Head Top (This is for HEADWEAR, much like the Headwear tag itself. Notably though, this is restricted to Animal Ears, Headdresses like for maids, and other things that go atop the hair.)

 - Head Sides (This is for horns. Specifically, demon, bull, etc horns. These are meant to jut out from above the ears.)

 - Forehead (Meant for single forehead horn, bindis, forehead jewels, tiaras, and so on. Needs more content.)

 - Ears (Meant for Demi Ears.)

 - Earrings (Self explanatory.)

 - Eyewear (Eyeglasses, goggles, blindfolds, other such accessories.)

 - Mouthwear (Note that the character mouths are very hard to 'decorate' right now due to AI limitations. In the future this might include various BDSM gags, braces, etc)

 - Half Helms (Heavy headwear that covers the head but leaves the face exposed.)

 - Full Helms (Full helmets that cover the entire head. Think like Crusaders or Medieval knights.)

 - Neckwear (Ties, scarves, necklaces, capes, etc)

 - Back Slot (Mostly wings and jetpacks, but can also be for capes)

 - Shoulders (Pauldron armor, stuff like that)

 - Arms (Long gloves, armbands, long sleeved shirts...)

 - Elbows (Elbow gloves mostly)

 - Wrists (Mittens, gloves, wristwatches, etc)

 - Hands (Rings, mittens, knuckle gloves, etc)

 - Breasts (While shirts do cover the breasts, this is typically for bras and nipplewear, which AI currently doesn't support but may in the future include nipple rings and the like)

 - Belly (Belly chains, clothes that cover the belly, belly sashes, etc)

 - Torso (These are shirts, blouses, the VAST majority of normal clothing options. This is one of two bread-and-butter tags you should use for random clothing)

 - Chestplate (Heavy armor that 'overpowers' most other clothing options. Goes over top of all other items and usually takes up the whole chest and even the arms.)

 - Upper Body (ANYTHING on the upper body can get with this tag. That includes armwear, headwear, etc. This is a VERY random tag to use.)

 - Tails (Animal tails, demon tails, etc, note that tails look like shit in current AI but they might improve in the coming weeks/months)

 - Lower Body (ANYTHING from the waist down)

 - Waist (These are pants, shorts, skirts, the VAST majority of normal clothing options. This is one of two bread-and-butter tags you should use for random clothing)

 - Underwear (Panties only. Does not apply to bras; use [Breasts] or [Bras] for those.)

 - Legs (These are for garter belts, longer pants, etc.)

 - Kneepads (Will add these eventually)

 - Feet (Shoes, boots, high heels, and so on)

The 'slot' section is the Core of Umi's clothing randomization. Pick a slot, maybe add a gender modifier, or a material type, or choose SFW/NSFW, and let the magic happen.
</details>
...................................