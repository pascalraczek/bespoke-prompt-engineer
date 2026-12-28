# Worked prompts

These are fictional briefs. Borrow the level of detail that fits the request. The user's own words, evidence and permissions come first.

## A design brief with competing opinions

**Notes**

> honestly I think we've got the film lab homepage backwards. gorgeous scans, but if it's my first roll what on earth am I meant to order? last review said keep it. I do like the contact sheet. look at refs/mail-in.png for how they explain posting a roll and refs/gallery.png for the scans. ours in photos/35mm. two homepage ideas. actually just build the strongest one, standalone html, leave site alone. regulars need the price list quickly.

**Prompt**

```text
Honestly, I think we've got our homepage backwards. The scans are gorgeous, but if I've just finished my first roll of film, what on earth am I meant to order?

The last review recommended keeping the page as it is. Have a look at it yourself. I do like the contact sheet and I'd be interested to see if you can give it a job to do. Could it help someone work out what they'll actually get back from us?

I'd like you to put these two references alongside our page.

- refs/mail-in.png — look at how they explain sending in a roll. At what point would you feel comfortable putting your film in the post?
- refs/gallery.png — look at how much room they give the scans. See how that approach holds up with our own work in photos/35mm.

Build the strongest idea as one standalone HTML homepage mockup. Leave the existing site untouched.

Open it on a phone and on desktop. Walk through it as someone with a first roll to send in, then as a regular who just wants to check the price. Where does either of them get stuck? Rework those parts before you show me.
```

## A local change with a small but important constraint

**Notes**

> captions editor. I like how the old one in legacy/editor lets you fly through a batch. try using both. new one's annoying when a save fails somewhere in the middle. you can't tell where you got to. fix locally. please don't make me confirm every save.

**Prompt**

```text
I like how quickly I can get through a batch of captions in our old editor. In the new one, if a save fails halfway through, I lose track of where I got to.

Take the same batch through legacy/editor and the new editor. Make a save fail in the middle. Can you tell which captions are safe, what's still in the editor and where to pick up again?

Fix this locally. I'll leave the details to you, but please don't make me confirm every save. Try the same failure again afterwards and check that I can finish the batch without losing an edit or slowing down the normal workflow.
```

## A close rewrite

**Draft**

> shorten this and keep it close. I think we can probably bin the old csv importer now. check the nightly job before we do. just tell me if it's safe, don't touch it.

**Prompt**

```text
I think we can probably bin the old CSV importer. Check whether the nightly job or anything else still uses it and show me what you found. Leave the code alone for now.
```
