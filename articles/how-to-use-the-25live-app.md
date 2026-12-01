---
title: "How to Use the 25Live App"
article_id: 58092679349907
url: https://support.optisigns.com/hc/en-us/articles/58092679349907-How-to-Use-the-25Live-App
section: "Calendar"
category: "Apps & Integrations"
updated_at: 2026-11-30T20:36:40Z
---

# How to Use the 25Live App

Article URL: https://support.optisigns.com/hc/en-us/articles/58092679349907-How-to-Use-the-25Live-App

### In this article, we'll show how to display your 25Live events on your digital signs with OptiSigns.

With the 25Live app, it's possible to display the published events from your CollegeNET 25Live calendar on your digital signs. Show a campus-wide agenda, the day's schedule for one room, or a sign beside a room's door that shows whether it's free right now. The app refreshes on its own, so your screens stay current as events change.

![25Live app Agenda layout listing the events happening now and later today, with times and rooms](https://support.optisigns.com/hc/article_attachments/58092665632275)

The app only reads and displays events. It never books rooms or changes anything in 25Live.

Let's get started.

---

## What You'll Need

- An OptiSigns account - the 25Live app is available on [every plan, including **Free**](https://www.optisigns.com/pricing)
- The link to a **published** 25Live Publisher calendar. Your 25Live administrator can give you this link. No 25Live username, password or API key is needed.
- An [OptiSigns-enabled device](https://support.optisigns.com/hc/en-us/articles/360021855653)
- A screen, set up and paired with OptiSigns ([see our Getting Started guide](https://support.optisigns.com/hc/en-us/articles/18823504383891))

> **TIP**
>
> To control exactly which events appear on your signs, ask your 25Live administrator for a Publisher calendar made just for signage.

---

## Creating a 25Live App

From the OptiSigns portal, go to **Files/Assets** and select **Apps**.

![OptiSigns Files/Assets page with the Apps button highlighted](https://support.optisigns.com/hc/article_attachments/58092618901267)

Search for **25Live** and select the **25Live** app.

![Add App dialog searched for 25Live, with the 25Live app card highlighted](https://support.optisigns.com/hc/article_attachments/58092645671955)

Paste your Publisher calendar link into **Calendar feed link**, then click **Apply**. The app reads your calendar and fills in its rooms, event types and organizations so you can choose from them below. It also sets the **Time zone** from the calendar.

![25Live form with a Name and a Publisher calendar link filled in, and the Apply button highlighted](https://support.optisigns.com/hc/article_attachments/58092666107155)

> **NOTE**
>
> Only 25Live Publisher links starting with **https://25livepub.collegenet.com/calendars/** work. Other calendar links, including **webcal://** links, can't be used.

Now fill in the following:

- **Name** - The name of your 25Live asset. This is for organizational purposes within OptiSigns only and will not display on your screens.
- **Layout** - What your sign shows. See below.
- **Design** - How the layout looks: **Timetable** (the default), **Campus panel**, **Day ruler**, **Photo board** or **Status field**. Switching designs keeps your other settings. With **Photo board**, also add a **Photo**.
- **Room on this sign** - The room the sign is for. Only shown with the **Room schedule** and **Room sign** layouts.
- **Event** - The event to follow. Only shown with the **Event rooms** layout, and lists events that use two or more rooms in the next 30 days.
- **Title shown on screen** - The title at the top of the screen. Leave it blank to use the calendar's name from 25Live.

![Layout dropdown open, listing Agenda, Event rooms, Room schedule and Room sign](https://support.optisigns.com/hc/article_attachments/58092641352211)

There are four layouts:

- **Agenda** - Events across many rooms, as shown at the top of this article. This is the default.
- **Room schedule** - One room's day, with what's on now and next.
- **Room sign** - One room, now and next. When nothing is booked, it shows the room as available.
- **Event rooms** - One event and the rooms it's using.

**Room Schedule**

![25Live Room schedule layout listing today's events in one room](https://support.optisigns.com/hc/article_attachments/58092646232851)

**Room Sign**

![25Live Room sign layout showing the room In use, minutes left, and what's on now, next and later](https://support.optisigns.com/hc/article_attachments/58092657235987)

**Event Rooms**

![25Live Event rooms layout showing one event and the two rooms it's using](https://support.optisigns.com/hc/article_attachments/58092657433491)

The screen adjusts the layout to landscape or portrait on its own. There's no setting for it.

---

## Event Filters

The **Event Filters** section chooses which events show. When you click **Apply**, the lists fill in from your calendar with everything ticked, so all published events appear until you narrow them down.

- **Rooms** - Pick rooms, or type a word and press Enter to show every room whose name contains it, including rooms added later. Only available with the **Agenda** layout.
- **Event types** - Only events of the ticked types show. Every type except maintenance is ticked by default.
- **Organizations** - Only events from the ticked organizations show. Every organization is ticked by default.
- **Calendars** - Only shown when your link combines several calendars. Only events from the ticked ones show.
- **Hide events expecting fewer than** - Hides events with fewer expected people, and events with no headcount in 25Live.
- **Only show events containing** - Shows only events whose title or organization has a word starting with one of these.
- **Hide events containing** - Hides events whose title or organization has a word starting with one of these.

![Event Filters section with the Event types list highlighted, every type ticked](https://support.optisigns.com/hc/article_attachments/58092620060179)

> **NOTE**
>
> On a **Room sign** or **Room schedule**, an event you've filtered out still shows as **Reserved**, so the room never looks free by mistake.

---

## Display, Theme and Advanced Settings

The **Display Options** section controls what's shown and how much fits on screen:

- **Show events for** - **Now and next**, **Today** (the default), **Today and tomorrow**, **Next 7 days** or **Custom**, up to 30 days ahead. Agenda only.
- **Hours to show** - Only events during these hours show: **Full day** (the default), **7 AM to 11 PM**, **8 AM to 5 PM**, **9 AM to 5 PM** or **Custom**.
- **When there are more** - **Page through** shows one page at a time; **Scroll** moves the list up slowly.
- **Event details to show** - Choose which details appear with each event, such as **Time**, **Room**, **Organization** and **Event type**.
- **Hide past events** - Removes events once they've ended. On by default.
- **Starting soon alert** - Marks an event as starting soon this long before it begins, from 5 to 60 minutes. The default is 15 minutes; choose **Off** to turn it off.
- **Show free time** - Shows the free time between events. Room schedule only, on by default.
- **Overnight & multi-day events** - Show them on every day they span (the default), or on their start day only.
- **Empty schedule message** - Your own text for when there are no events. Leave it blank to show the default message.

![Display Options section with Show events for highlighted, set to Today](https://support.optisigns.com/hc/article_attachments/58092620166035)

The **Theme Settings** section sets the look:

- **Theme** - **Light** (the default), **Dark** or **Custom**. Choose **Custom** to pick your own colors.
- **Logo** - Add your school's logo.
- **Font size** - How large the text appears.
- **Show event titles in all caps** - Off by default.

The **Advanced** section holds the remaining options:

- **Time format** - **12-hour** (the default) or **24-hour**.
- **Date format** - How dates are written.
- **Time zone** - Set from the calendar when you click **Apply**. Screens in another time zone still show campus time.
- **Language** - **English** (the default), **Español**, **Français**, **Deutsch** or **Svenska**.
- **Check for changes every** - How often the app reads your calendar for new or changed events: **10**, **15** (the default), **30** or **60** minutes.

Now hit **Save**. You'll have created a 25Live app, and it will appear in your **Files/Assets**.

![Saved 25Live app with the calendar link locked and the Refresh Data button highlighted](https://support.optisigns.com/hc/article_attachments/58092642343699)

> **IMPORTANT**
>
> Once the app is saved, its calendar link can't be changed. To show a different calendar, create a new 25Live app.

To pull in changes right away instead of waiting for the next check, double-click your 25Live app in **Files/Assets** and click **Refresh Data**. You'll see **Data refreshed**, and your screens update within a minute or two.

---

## Deploying a 25Live App

To push your 25Live app to a screen, go to the **Screens** tab, then click **Edit** next to the screen you want to display it on.

![Screens list with the Edit button highlighted on a screen row](https://support.optisigns.com/hc/article_attachments/58092642481555)

The **Edit Screen** pop-up will appear. Select **Asset** under **Content Type**, then hit **Change** next to **Selected Asset**.

![Edit Screen dialog with Content Type set to Asset and the Change button highlighted](https://support.optisigns.com/hc/article_attachments/58092667710355)

The **Select Asset** window will open. Search for your 25Live app, click it, then hit **Select**.

![Select Asset dialog with the 25Live asset selected](https://support.optisigns.com/hc/article_attachments/58092658344339)

Back in **Edit Screen**, hit **Save**. Your events will now display on your screen.

Your 25Live app can also be displayed in a [Playlist](https://support.optisigns.com/hc/en-us/articles/28295104605843) or Schedule, or as one zone of a [Split Screen](https://support.optisigns.com/hc/en-us/articles/360026559573).

---

## Troubleshooting

Here are a few of the more common issues our customers may face when using the 25Live app, and how to solve them.

#### "Paste a 25Live Publisher calendar link" or "Only 25Live Publisher calendar links can be read"

The link isn't a 25Live Publisher calendar link. Ask your 25Live administrator for the Publisher link, which starts with **https://25livepub.collegenet.com/calendars/**.

#### "The calendar did not answer in time" or "The calendar could not be reached"

25Live didn't respond. Wait a moment, then click **Apply** again.

#### "Too many imports in a minute" or "The calendar is limiting requests"

Wait a minute, then click **Apply** (or **Refresh Data**) again.

#### "The calendar has no events in the next months"

The calendar has no published events coming up. Check with your 25Live administrator that events are published to it.

#### "Click Apply to read the calendar, then Save"

You tried to save before the calendar was read. Click **Apply** next to **Calendar feed link** first, then **Save**.

#### No Events Show on the Screen

The calendar may have no published events in the time range you chose, or your **Event Filters** may be hiding them. Widen **Show events for** or **Hours to show**, or clear your filters.

#### A Room Is Missing From the List

A room only appears once it has a published event in 25Live. After that, open the saved app and click **Refresh Data**.

#### My Screen Isn't Showing the Latest Changes

The app checks your calendar on the schedule set in **Check for changes every**. Click **Refresh Data** to update right away. If 25Live can't be reached, your screen keeps showing the last events it read.

25Live is a registered trademark of CollegeNET, Inc.

---

## Contact Support

Visit the [OptiSigns Help Center](https://support.optisigns.com/hc/en-us) or contact [support@optisigns.com](mailto:support@optisigns.com) for additional help with the 25Live app.

---

## Related Articles

- [How to Use the Calendar Mix app](https://support.optisigns.com/hc/en-us/articles/4408052949139?ref=related)
- [How to Use the Simple Calendar App](https://support.optisigns.com/hc/en-us/articles/360041481553?ref=related)
- [How to Create & Use Playlists](https://support.optisigns.com/hc/en-us/articles/28295104605843?ref=related)
- [How to Create and Use the Split Screen App](https://support.optisigns.com/hc/en-us/articles/360026559573?ref=related)
- [OptiSigns - Getting Started Guide](https://support.optisigns.com/hc/en-us/articles/18823504383891?ref=related)
