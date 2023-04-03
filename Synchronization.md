In this plugin, "synchronization" refers specifically to downloading data from iNaturalist to be applied to your Lightroom Catalog.

## Limitations

The iNaturalist API only provides limited metadata for photos, which means that it can be hard to find specific photos within your Lightroom Catalog which actually belong to an observation. Currently we search on the time and GPS co-ordinates of the observation (not of a photo within an observation!), and, if necessary, try to refine that based on crop dimensions.

Many wildlife photographers will shoot bursts of photos, firing off a few photos a second, picking only one of them to show the world. If you keep the other photos in your catalog, when you try to synchronize from iNaturalist it's uncertain which photo of the burst is the correct one to tag.

To make things even more tricky, the iNaturalist web interface seems to remove the seconds value from photo timestamps when it constructs observation times. That means that every photo taken within the whole minute becomes a candidate.

## Mitigations

### <a name="syncSearchIn" />"Only search for photos in"!?

As you saw above, the limitations of the iNaturalist API make it tricky to find specific photos which match your iNaturalist observations. If you have a collection which contains the photos you've uploaded to iNaturalist you can have the synchronization only search in there to find potential matches. So, if you selected only one out of a burst of photos, you're much more likely to find the right photo.

For example: Before using this plugin I used to flag everything I would upload, so I created a smart collection for all my flagged photos and use that for the synchronization. I went from finding only about 30 photos out of approximately 1200 observations to matching most of them.

Searching within a smaller number of photos may also help synchronization go a little bit faster.