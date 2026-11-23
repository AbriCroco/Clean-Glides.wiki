<h1 align="center">Setup Clean Glides For Cubase</h1>

In this guide, we will see how to properly route Clean Glides to your MPE instrument (Pigments by Arturia in this example), specifically covering Cubase's specifications.

<h2>Initial Routing</h2>

<h3>Add Clean Glides</h3>

- Right-click on your track rack and select **Add Instrument Track**.
- In the instrument drop down menu, select **Clean Glides** and click on **Add Track** at the bottom.
- If not already selected, select Clean Glides' track.
- In the **Inspector** tab (on the left side of your main window), set the output channels to **Any**.

For an illustrated example, please see below:

<p align="center">
<img width="960" height="540" alt="Add Clean Glides" src="https://github.com/user-attachments/assets/bb57eb41-38ed-4c63-a550-e739c0d7f4c9" />
</p>

<h3>Add Your Instrument</h3>

- As before, right-click on your track rack and select **Add Instrument Track**.
- In the instrument drop down menu, select your MPE-compatible instrument (Pigments in this case) and click on **Add Track** at the bottom.
- In your instrument settings, enable MPE.
- If not already selected, select your instrument's track.
- In the **Inspector** tab, set the MIDI input to **Clean Glides - MIDI Output**.
- Set the input and output channels to **Any**.
- Enable monitoring for the track (the speaker icon next to the recording icon on your instrument track). It should be orange when enabled.


For an illustrated example, please see below:

<p align="center">
<img width="960" height="540" alt="Setup instrument" src="https://github.com/user-attachments/assets/ec5a16e2-28b4-4f3c-94b5-9f94b0a55438" />
</p>

<h2>Assign Channels</h2>

After the initial setup above, you should hear your instrument play when you play notes on the piano roll or your MIDI keyboard, even when your instrument track is not selected and only Clean Glides' track is selected. Polyphony is kept at this stage, however, your notes will not glide as you will need to assign them to different channels.

Feel free to compose your desired piece of work at this stage and assign your notes later. To do so in Cubase:

- Open the **MIDI Editor**.
- Select all the notes you wish to assign to a channel.
- In the top section of the editor, under the **Channel** column, enter your desired channel (2-16).
- Repeat the last two steps until all the notes are assigned to a channel other than the first one.

While assigning your notes, please keep the following rules in mind:

- **Channel assignment:** Only notes assigned to channels 2-16 will glide. Channel 1 is passed through untouched.
- **Same channel:** To glide from one note to another, both notes must be assigned to the same channel.
- **Note overlap:** Notes must slightly overlap for a glide to occur. If they do not overlap, the next note will play without gliding.
- **Monophony:** Each channel from 2-16 is monophonic and can only play one note at a time. Channel 1 remains polyphonic, provided your instrument supports it.
- **Chords:** To play chords with gliding, assign each note to its own channel. In the next chord, reuse the same channels for the notes you want to glide from.

To better understand how channel assignment works, please see [Understanding anchor notes and bend range](https://github.com/AbriCroco/Clean-Glides#understanding-anchor-notes-and-bend-range) as well as the [Illustrated example](https://github.com/AbriCroco/Clean-Glides#illustrated-example) from the README.

Below is an illustrated example of how to assign channels in Cubase:

<p align="center">
<img width="960" height="540" alt="Assign Channels" src="https://github.com/user-attachments/assets/337a4c4b-6497-42b0-8202-3b8b0ab9e8ca" />
</p>
