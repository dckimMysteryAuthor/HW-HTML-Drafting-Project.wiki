# Document Reflow and Z-Index

[Return to 'Introduction to the HW HTML Drafting Project'](a_Introduction-to-the-HW-HTML-Drafting-Project)

![One Large Star Centred on a Ribbon](./0_images/e_hbl.png)

You are in luck! And if you are looking for a quick reference, here is one now!

![Here is a reference for V and Z, which gives document reflow and z-index](./1_keymaps/p_keymap.png)

The `V` key is always the same and will reflow the complete document.

If you use `shift + V` you will reflow the whole document but also give preference to the colour groups, i. e. anything in the grey group will be at the top(ordered within the group), then likewise pink, then blue.

Right? Next thing:

The `Z` key works in **construction mode only**! That is when the caps-lock key is turned on. It will set all of the "z" index values in the document, if not set already, and it might reverse them if you press it a second time.

The `shift + z` key will set the z-index also, across the whole document, only it will respect the colour groups. First Pink, then Grey, then Blue.

That ordering is not the same as the ordering that will be given when you re-flow the document using `shift + V`. This is because of a fairly obvious preference that you will probably agree with.

## Explaining the difference in preference between document flow and z-index

Essentially, and given in short, I will tell you that, because we have exactly three groups, Pink, Grey, and Blue, we have a very natural "Foreground", "Middleground", and "Background" that can be achieved. 

From the visual perspective: Pink will become the background, Grey will become the middleground, and Blue will become the foreground. This is very useful because we will know exactly which of the three echelons the visual layers will be ending up in. Of course, we must use `shift + V` to get this triple effect.

# Pink, Grey, Blue

Pink is the bottom, Grey is the middle, and Blue will be the top. Every Grey part will be above everyth Pink part, and every blue part will be above both Pink and Grey parts. I hope that this is written clearly, because this is a very important thing.

# There is also single control to raise or lower the part

The single controls are available on the `HJKL` keys after we use `Z` while in **construction mode**.

`J and K` will move the part up or down by one.

`H and L` will set the part highest or lowest.

If we use `shift + H,J,K, or L` then we have the action restricted within the context of the group.

That can be very useful too! If you don't even realize that works that way, you will still generally benefit by using the keys with `shift`.

Without `shift` the keys will make actions in the scope of the entire document.(i. e. `H` makes the part to the highest in the document)

# The difference between `Z` and `V` is good.

These two buttons do not do the same thing, but, their actions are related in the sense that we should probably use both of them at very least once before we save the finished document. Otherwise the document order and z-order will both be exactly the order that we have entered the parts in.

Key-Point: The Grey group is the highest in the document and even though it will become the middle ground of the document. This is important because any search engine scanning the page will encounter the textual parts and important images first if we make sure that we put those things into the grey colour group before using the `V` key, and before we have saved the document.

Don't worry, the document re-flow will not effect the visual order of the parts of the document or the text. This is because everything is positioned in the document using absolute positioning. The main difference will be that we have total control over what part of our content will appear to be at the top when the search engines come along to index it.

Good News Isn't It!?
