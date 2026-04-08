# Wratten Filter Node

## Introduction

The Wratten Filter node provides a physically accurate simulation of classic Kodak Wratten optical glass filters.

Unlike standard digital color tints, which simply multiply RGB values, this node performs true spectral integration. It converts your input image into a simulated spectral power distribution, applies the exact wavelength transmission curve of the selected physical filter, and mathematically reconstructs the resulting light back into an sRGB image. This results in highly authentic color shifts and contrast changes, exactly as if you had placed a physical glass filter in front of your camera lens.

In the real world, how filters are labeled is a “bad news, good news" story. The bad news is that there is no standard description for the most commonly used filters. Kodak has used two different methods, and other manufacturers use their own designations. The good news is it really doesn't matter. We settled on the Wratten designations for convenience.

![Wratten Filter Node](https://github.com/user-attachments/assets/5db24047-a6c2-49b1-aa13-d10316870a78)

### Inputs

Required:

*   **image**: The input image you want to apply the filter to.
*   **filter**: A dropdown menu containing the library of standard Wratten filters (e.g., No. 8 Yellow, No. 25 Red, No. 47 Deep Blue).

Optional:

*   **filter\_factor**: _Default 1.0._ Physical filters block some amount of light, resulting in a darker image. In real-world photography, you compensate for this using a "Filter Factor" (increasing exposure time). This slider allows you to manually multiply the exposure of the filtered image.  
    **auto\_filter\_factor**: _Default False_. When enabled, the node automatically calculates and applies the mathematically perfect exposure compensation based on the specific filter's known visual transmission rate.

### Outputs:

*   **image**: The final, filtered image.

## Wratten Filters in Black-and-White Film Photography

In black-and-white photography, the magic of Wratten filters becomes apparent. Since the final image renders everything as shades of grey, a colored filter doesn't tint the image — instead, it manipulates the tonal contrast between different-colored subjects in the scene. A particular colored filter allows in more light of its associated color and less light of its complementary color. This creates separation and drama that would otherwise be lost in a flat, grey rendering.

There are only about six common filter colors generally useful with black-and-white film: yellow, yellow-green, green, orange, red, and blue. Precise colors may vary slightly from manufacturer to manufacturer, but they are usually close enough not to be a problem. Just keep in mind that the most reliable filter factors are in the film's data sheet, not the one that comes with the filter. Kodak uses Wratten numbers for describing various filters. Once you know that a No. 8 filter is yellow, you can use the filter factor for any similar yellow filter, regardless of the manufacturer's name.

Here are the most common filter colors used with black and white film, and some of their applications:

### Yellow (Wratten No. 8, also called K2 or Y2).

<img width="192" height="192" align="left" alt="yellow_8" src="https://github.com/user-attachments/assets/e84ca8a6-be39-4dcc-ae15-3e1a99bc32b4" />
The No. 8 is the foundation of the entire contrast filter family — the starting point, the baseline, the filter that defines what “corrected” looks like before any deliberate manipulation begins. The No. 8 is the most widely recommended general-purpose filter for black-and-white outdoor photography, and many experienced photographers kept one permanently mounted on the lens as a matter of course. Its effect is not dramatic; it is corrective. The No. 8 does not transform the scene — it restores it to something closer to what the eye actually saw.

The correction it provides addresses a fundamental limitation of panchromatic film. Although panchromatic emulsions are sensitive across the visible spectrum, they are disproportionately sensitive to blue and ultraviolet light — far more so than the human eye. In daylight, this imbalance causes the sky to appear nearly featureless, a pale tone that washes out clouds and reduces the sky to a blank expanse of near-white. The No. 8 absorbs blue and violet wavelengths while passing yellow, green, orange, and red freely. The result is a modest but meaningful darkening of the sky, enough to separate clouds from their background and restore the tonal relationship between sky and land that the eye perceives naturally. This is not the dramatic darkening of an orange or red filter; it is the rendering that a technically accurate emulsion would have produced if its spectral sensitivity matched the eye's.

In landscape photography, the No. 8's value extends beyond the sky. Foliage, which the eye reads as a range of distinct greens, is rendered on unfiltered film as a compressed, muddy range of similar gray tones. The No. 8 brightens and separates these greens slightly, restoring some of the tonal variety that the eye perceives in a leafy scene. Atmospheric haze is not cut through aggressively — the No. 8 is not a haze-penetration tool — but the blue scatter that haze introduces is reduced, and distant subjects gain a modest improvement in tonal separation. For general outdoor work where the goal is simply an accurate, natural-looking rendering, the No. 8 is usually the first filter to consider.

For portraits, the No. 8 is equally benign. Skin tones are rendered naturally, without the smoothing and lightening that a red or orange filter produces, or the slight coolness of a green filter. It is not a portrait specialist, but it causes no harm, and for outdoor portraits where the sky and surroundings also need to look right, it is often the most balanced choice.
<br clear="left"/>

### Yellow-Green (Wratten No. 11, also called Xl or YG1).

<img width="192" height="192" align="left" alt="yellow_green_11" src="https://github.com/user-attachments/assets/8b509fb0-97d1-4a35-b7bd-a01874b1dad9" />
The No. 11 is the most balanced filter in the black-and-white photographer’s kit — the one that sits precisely at the junction of two worlds. Its yellow-green color means it shares qualities with both the yellow and green filters without fully committing to either. This gives it a range of applications that neither family can match on its own, and it is the reason many photographers regard it as the single most versatile contrast filter available.

The No. 11 serves as a correction filter for tungsten illumination. Where the No. 8 corrects panchromatic film’s excessive blue sensitivity under daylight, the No. 11 addresses the opposite problem: the excessive redness of light produced by any lamp that works by heating a wire filament — ordinary household bulbs, photo-floods, and the old-fashioned flashbulb all fall into this category. Fluorescent tubes and electronic flash do not. Under tungsten light, panchromatic film responds too strongly to the warm, red-heavy spectrum of the source, and the No. 11 counteracts this by suppressing the red end of the spectrum while passing the green and yellow wavelengths more freely. Just as the No. 8 is the recommended standard filter for outdoor panchromatic work in daylight, the No. 11 holds the equivalent position for tungsten-lit interiors.

But the No. 11’s usefulness extends well beyond its corrective role indoors. In daylight, it functions as a gentle but effective contrast filter that combines the sky-darkening action of a yellow filter with the foliage-brightening action of a green filter — two effects that most filters can only deliver one at a time. Blue skies are darkened moderately, enough to separate clouds from the sky without the heavy-handed drama of an orange or red filter. At the same time, green foliage is brightened and separated, rendering the varied tones of leaves, grass, and vegetation with a natural luminosity that panchromatic film alone tends to flatten into muddy uniformity. For landscape photographers who want both effects simultaneously — a controlled sky and vibrant foliage — the No. 11 is often the most direct answer.

For portraits, the No. 11 has a long-established reputation as one of the most flattering filters available. Light yellowish-green filters were historically used as standard portrait filters for panchromatic film precisely because they render skin tones as smooth, natural shades of gray while darkening deep reds and blues to provide tonal separation from backgrounds and clothing. The No. 11 achieves this without the complexion-smoothing excess of a red filter or the slightly cool quality of a pure green. Freckles and minor blemishes, which are often red-toned, are moderately suppressed. The result is a portrait rendering that is clean and flattering without looking artificially processed.
<br clear="left"/>

### Deep-Yellow or Orange (Wratten No. 15, also called G or O).

<img width="192" height="192" align="left" alt="deep_yellow_15" src="https://github.com/user-attachments/assets/0cb6c503-1e86-42e1-83df-9c29509e91ef" />
The No. 15 occupies the most productive middle ground in the contrast filter family. It is strong enough to produce results that are immediately and unmistakably visible in the finished print, yet restrained enough that those results still look like a photograph of the world rather than an interpretation of it. Where the No. 8 corrects, the No. 15 enhances. Where the No. 25 transforms, the No. 15 dramatizes. For many photographers working in black and white, it is the filter they reach for most often.

Spectral behavior places the No. 15 at the boundary between deep yellow and orange. It transmits light above roughly 520 nanometers, which means it passes yellow, orange, and red freely while blocking blue and violet almost completely, and beginning to suppress the lower end of the green spectrum as well. The practical effect on panchromatic film is a significant darkening of blue skies — considerably more pronounced than the No. 8, and enough to make clouds stand out with real authority against a sky that reads as a rich, mid-tone gray rather than the near-white of an unfiltered exposure. The same blue-blocking action effectively cuts through atmospheric haze, restoring tonal separation in distant landscapes that would otherwise be flattened by scattered light.

The filter’s strength with sunlit surfaces is one of its most valued qualities. Stone, brick, sand, wood, concrete, and snow all respond well, with their warm-toned textures lifted and separated from cooler shadows, giving architectural and landscape subjects a three-dimensional solidity. Sunset and golden-hour scenes are rendered with particular brilliance, the warm light of low sun transmitted freely while any residual blue in the sky is suppressed. This makes the No. 15 the natural choice for late-afternoon landscape work, where the quality of light already favors the warm end of the spectrum.

Greens are treated with more nuance than the No. 8 provides. Foliage is moderately darkened rather than lightened, which tends to increase the visual separation between green vegetation and warm-toned architectural or geological subjects. This is often desirable in landscapes where the goal is to make a building or rock face stand out against surrounding trees, but it means the No. 15 is less suited than a green filter to scenes where the primary interest is in the foliage itself.

For portraits, the No. 15 handles skin tones well. Warm flesh tones are passed freely, and the filter’s moderate suppression of blue and green gives Caucasian complexions a smooth, flattering quality without the heavy-handed effect of a red filter. Blemishes and redness are somewhat reduced. It is not the standard portrait filter, but it is a reasonable choice when shooting outdoors in strong sunlight, where the sky and background need to be controlled simultaneously.
<br clear="left"/>

### Red (Wratten No. 25, also called A or Rl)

<img width="192" height="192" align="left" alt="red_25" src="https://github.com/user-attachments/assets/982bc3d2-de0b-4a16-821d-bf4360ea16b6" />
The No. 25 is the workhorse of the red filter family and one of the most powerful contrast tools available to the black-and-white photographer. Where the No. 15 deepens and dramatizes, the No. 25 transforms. It blocks blue and green light almost entirely, passing only the red end of the spectrum, and the results on panchromatic film are striking: blue skies darken to near-black, white clouds stand out with stark brilliance, and the tonal hierarchy of the scene is completely restructured around warmth and luminosity.

In landscape photography, the No. 25 is the filter of choice when drama is the explicit goal. Haze and atmospheric scatter, which are caused primarily by blue light, are cut through aggressively, revealing distant detail that would be lost on unfiltered film or even with an orange filter. Sunlit stone, sand, wood, and architectural surfaces are rendered with heightened texture and depth, their warm tones lifted while cooler shadows hold firm. Foliage, which reflects a surprising amount of red and infrared light, is considerably lighter than the eye expects — sometimes approaching the luminous, near-white quality associated with infrared film, particularly when the No. 25 is used on emulsions with extended red sensitivity.

For portraits, skin tones are lightened and smoothed as the filter passes the red wavelengths dominant in flesh tones, but the same action that flatters the complexion will darken lips and eyes considerably, and any blue or green elements in the scene — clothing, backgrounds, eyes — will render very dark. Used deliberately, this can produce a striking, high-contrast portrait with a quality that is difficult to achieve any other way. Used carelessly, it can produce results that look unnatural.
<br clear="left"/>

### Light Blue (Wratten No. 38).

<img width="192" height="192" align="left" alt="light_blue_38" src="https://github.com/user-attachments/assets/5370942a-f739-44a7-9304-88254912c4f1" />
If No. 38 is a more measured blue filter when compared to the No. 47 filter. It is a lighter, less saturated blue filter whose defining characteristic is strong red absorption, with moderate absorption of ultraviolet and some green. The result is a filter that tilts the tonal scale firmly against warm tones without the full-spectrum aggression of the No. 47 — a distinction that makes it considerably more versatile in everyday photographic use.

In black-and-white photography, the No. 38 darkens reds, oranges, and warm skin tones noticeably while allowing blue and much of the green spectrum to pass relatively freely. This makes it a useful tool in situations where the No. 47 would be too heavy-handed: where the photographer wants to separate warm-toned subjects from cooler surroundings, or to add tonal depth to a scene without committing to the dramatic haze-intensifying and sky-lightening effects of the deeper blue filter. Like the No. 47, it will accentuate atmospheric haze and mist in outdoor scenes, though with less force.
<br clear="left"/>

### Very Light Green (Wratten No. 66).

<img width="192" height="192" align="left" alt="light_green_66" src="https://github.com/user-attachments/assets/ae918bc4-d18e-45a7-8373-d9bde510b19d" />
The No. 66 is the gentlest of the green filters, sitting between the yellow-green No. 11 and the fuller green of the No. 58. It passes a broad band of green light while imposing only a modest exposure penalty, making it one of the most versatile and least demanding filters in the green family.

In black-and-white photography, its primary strength is foliage. Without any filter, panchromatic film tends to render green leaves and grass as flat, muddy grey, with different shades of green merging into a single undifferentiated tone. The No. 66 corrects this by brightening green subjects, separating tonal values within foliage, and restoring the sense of texture and depth that the eye perceives in a leafy scene. Because its effect is light rather than aggressive, it is particularly well-suited to scenes where natural-looking greens are the goal rather than dramatic contrast.

Unlike the No. 58, which blocks red and blue strongly enough to darken skies noticeably and impose a significant filter factor, the No. 66 achieves its foliage brightening with a subtler touch. Reds and warm tones are moderately darkened, which can add useful separation in mixed outdoor scenes, and the blue sky is darkened only slightly. This restraint makes it a practical everyday filter for landscape and nature photography, where the photographer wants improved tonal rendering without committing to the heavier exposure compensation required by stronger green filters.
<br clear="left"/>
