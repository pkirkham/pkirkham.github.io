---
layout: article
title: Getting Seismic Into Pyrus
modified:
categories: pyrus
excerpt: Importing Equinor's Volve 3D seismic into Pyrus. Reading the SEG-Y headers, checking the geometry, and converting the volume once to a compressed HDF5 cube.
tags: [segy, seismic_import, hdf5, volve, pyrus_suite]
image:
  feature: feature-getting-seismic-into-pyrus-1024x256.jpg
  teaser: teaser-getting-seismic-into-pyrus-400x250.jpg
  linkedin: teaser-getting-seismic-into-pyrus-400x250.jpg
  thumb:
comments: false
mathjax: false
---

Seismic data almost always arrives as SEG-Y. That is both a blessing and a nuisance. The blessing is that the format is universal: every seismic contractor, processing house and interpretation package can read it. The nuisance is that SEG-Y is a container, not a promise. The standard says where the important numbers ought to be, and a great many files put them somewhere else.

Getting a cube into Pyrus is therefore less about copying bytes and more about reading the file's own description of itself. Pyrus does that before it converts anything. The import wizard's second step is the SEG-Y inspector: the same panel you can open from the Tools menu. You set the trace header byte locations, look at the range and number of distinct inlines and crosslines, and preview a line straight from the file. Only then do you press the button that writes the HDF5 cube.

For this post I used Equinor's **Volve** data set. Volve is a small oil field in the Norwegian North Sea that produced from 2008 until 2016, and in 2018 Equinor released essentially everything about it: seismic, wells, production data and interpretations (Equinor, 2018). That makes it a good data set for a public walk-through, and it is the same volume I used for the horizon-picking post.

The file is the Volve 3D volume in time, `ST0202R08_PZ_PSDM_FULL_OFFSET_PP_TIME.MIG_FIN.POST_STACK.3D.JS-017534.segy`. It is a time volume, not a depth volume, which matters later.

## Why SEG-Y Needs Looking At

A SEG-Y file is a stack of three different things:

- a 3200-byte textual header, forty 80-character cards of human-readable notes;
- a 400-byte binary header, with the sample format, sample interval, number of samples, SEG-Y revision and similar file-wide settings;
- one 240-byte trace header in front of every trace, followed by that trace's samples.

The trace header is where the survey geometry lives. Inline number, crossline number, X and Y coordinates, number of samples and sample interval are all fields in those 240 bytes. The standard gives each field a byte position, but it also allows variations, and decades of processing systems have taken full advantage. A file may put the inline number somewhere other than the standard position, and the coordinate fields may not be four-byte integers at all. The textual header may be EBCDIC or ASCII.

There is no 2D/3D flag. Pyrus decides by reading the inline and crossline numbers from every trace header and counting how many distinct values it finds. If there is more than one distinct inline **and** more than one distinct crossline, it treats the file as a 3D volume; otherwise it treats it as a single 2D line. That is a sensible rule, but it also means the decision is only as good as the byte locations you give it. Point the inline box at the crossline field and you will get a beautifully consistent survey with its axes swapped.

## Reading the Headers First

The inspector is at **Tools > Seismic > View SEG-Y Headers**, and there is a button for it on the Tools toolbar. If a SEG-Y file is already open in an editor, the inspector opens that file; otherwise it shows a file chooser titled **Inspect SEG-Y File**, filtered to `*.sgy` and `*.segy`, with an **Inspect** button. The inspector then opens as a docked window called **SEG-Y File Inspector**.

<figure>
	<a href="{{ site.url }}/images/Pyrus/segy-inspector-tool/segy-inspector-text-header.png" data-lightbox="image-1" data-title="The Textual File Header tab of the SEG-Y File Inspector.">
		<img src="{{ site.url }}/images/Pyrus/segy-inspector-tool/segy-inspector-text-header.png" alt="The Textual File Header tab of the SEG-Y File Inspector."/>
	</a>
	<figcaption><strong>Figure 1: The Textual File Header tab of the SEG-Y File Inspector.</strong></figcaption>
</figure>

The window has five tabs, and they answer different questions.

Above the tabs sit two panels that are always visible. **Data Encoding** holds the **Text**, **Data Endian**, **Data Format** and **Integer Format** choices. **File Structure** holds the six byte offset boxes and, for each of them, the value on the first trace, the range across the survey and the number of **Distinct** values. This is the panel that tells you whether the geometry has been read correctly, and it is the one to watch before an import.

**Textual File Header** shows the forty cards as text. The **Text** radio buttons switch between **EBCDIC** and **ASCII**. If the header looks like punctuation soup, the file is probably using the other encoding.

**Binary Header** lists the forty binary header fields in a table. This is where you check the SEG-Y revision, the number of extended textual headers, whether the trace length is fixed, the data format and the endianness. Pyrus reads the data format from the file and selects it in **Data Format**; **Data Endian** and **Integer Format** are there because not every file follows the big-endian, two's-complement defaults.

<figure>
	<a href="{{ site.url }}/images/Pyrus/segy-inspector-tool/segy-inspector-binary-header.png" data-lightbox="image-2" data-title="The Binary Header tab lists the forty binary header fields, including the SEG-Y revision and data format.">
		<img src="{{ site.url }}/images/Pyrus/segy-inspector-tool/segy-inspector-binary-header.png" alt="The Binary Header tab lists the forty binary header fields, including the SEG-Y revision and data format."/>
	</a>
	<figcaption><strong>Figure 2: The Binary Header tab lists the forty binary header fields, including the SEG-Y revision and data format.</strong></figcaption>
</figure>

**Trace Header** has a trace spinner and a table of the eighty-eight trace header fields for the selected trace, giving the name of each field and its value. Below it are the trace values and a display of the trace samples with a histogram. This is the place to confirm that a particular field really does contain what you think it does, trace by trace, before you trust a byte offset for the whole survey.

**Geometry** is the tab that matters for the survey location. It holds the map axes, and an **Estimate From Trace Headers** button that fills them from the coordinate fields.

**Line Preview** reads a whole inline or crossline straight from the file and draws it. You choose **Inline #** or **Crossline #**, set the line number, and the preview appears. Nothing has been converted; this is the SEG-Y file being read through the byte locations currently in the panel.

<figure>
	<a href="{{ site.url }}/images/Pyrus/segy-inspector-tool/segy-inspector-inline-preview.png" data-lightbox="image-3" data-title="The line preview reads an inline straight from the file, before any conversion, using the byte locations in the panel.">
		<img src="{{ site.url }}/images/Pyrus/segy-inspector-tool/segy-inspector-inline-preview.png" alt="The line preview reads an inline straight from the file, before any conversion, using the byte locations in the panel."/>
	</a>
	<figcaption><strong>Figure 3: The line preview reads an inline straight from the file, before any conversion, using the byte locations in the panel.</strong></figcaption>
</figure>

## The Byte Offsets That Matter

Six trace header fields control almost everything:

| Control | Default | What it does | When to change it |
| --- | --- | --- | --- |
| Samples Per Trace | 114 | Byte offset of the number of samples in each trace | When the file does not follow the SEG-Y default; the range and distinct counts will look wrong if this is misplaced |
| Sampling Interval | 116 | Byte offset of the sample interval, in microseconds | When the interval shown is zero or implausible for the file |
| Inline Number | 188 | Byte offset of the inline number | When the distinct inline count is wrong or the line preview runs in the wrong direction |
| Crossline Number | 192 | Byte offset of the crossline number | When the distinct crossline count is wrong or the line preview runs in the wrong direction |
| X Co-ordinate | 180 | Byte offset of the X coordinate | When the map axes estimate or the survey location is wrong |
| Y Co-ordinate | 184 | Byte offset of the Y coordinate | When the map axes estimate or the survey location is wrong |

The numbers in the boxes are offsets from the start of the trace header, counted from zero. The small label beside each box gives the offset of the last byte of the field: one more than the box value for the two-byte fields and three more for the four-byte fields, so the default inline offset of 188 is labelled **-> 191**. Byte numbers in a SEG-Y specification count from one, so byte number 1 is offset 0, and the inline number at offsets 188 to 191 is bytes 189 to 192 in the specification.

Changing any of these boxes makes Pyrus rebuild its trace index. The **Distinct** column then tells you how many different values it found. On Volve many traces share each inline and crossline label, so the distinct counts are the number of inlines and crosslines in the survey. TODO: the Volve inline and crossline counts, read from the File Structure panel.

The trace header table gives you the values but not the offsets, so the way to find an offset is to try it: enter a candidate, press Enter, and check that the **1st Trace** value now matches the value of the same field in the trace header table. If the counts are not what the processing report says, or the line preview looks like noise, the byte locations are the first thing to check. It is usually faster to try a neighbouring offset than to hunt through the textual header for an answer.

One more thing to know about the offsets. Pyrus can write them into the SEG-Y file itself, in the binary header, with the inspector's **Save Header Byte Locations** button. After that, Pyrus reads them when it opens the file, so the next import uses them without anyone having to remember them. It does mean the file is changed, so do it on a copy if the file is your archive.

## Importing the Cube

Import starts at **File > Import Data**, which is also on the File toolbar. The wizard is titled **Import Data Into Pyrus Suite**.

<figure>
	<a href="{{ site.url }}/images/Pyrus/segy-import-wizard/segy-import-data-select.png" data-lightbox="image-4" data-title="Choosing the seismic importer in the first step of the Import Data wizard.">
		<img src="{{ site.url }}/images/Pyrus/segy-import-wizard/segy-import-data-select.png" alt="Choosing the seismic importer in the first step of the Import Data wizard."/>
	</a>
	<figcaption><strong>Figure 4: Choosing the seismic importer in the first step of the Import Data wizard.</strong></figcaption>
</figure>

The first step, **Choose data type and file location**, has a tree of importers and a file path. Under **Seismic Data** the entry is **2D and 3D SEG-Y Seismic Data [***.sgy]**. Select it, use **Browse ...** to find the Volve file, and click **Next**.

The second step is called **Data import settings**, and it is the inspector again. The same tabs, the same byte offsets, the same File Structure panel and line preview. This is the point of the design: you are not asked to import first and inspect afterwards.

<figure>
	<a href="{{ site.url }}/images/Pyrus/segy-import-wizard/segy-import-inspector.png" data-lightbox="image-5" data-title="The second step of the wizard embeds the same SEG-Y inspector, so the header and geometry checks happen before the import starts.">
		<img src="{{ site.url }}/images/Pyrus/segy-import-wizard/segy-import-inspector.png" alt="The second step of the wizard embeds the same SEG-Y inspector, so the header and geometry checks happen before the import starts."/>
	</a>
	<figcaption><strong>Figure 5: The second step of the wizard embeds the same SEG-Y inspector, so the header and geometry checks happen before the import starts.</strong></figcaption>
</figure>

Set the byte offsets, wait for the index to build, check the **Distinct** counts, and preview at least one inline and one crossline. If they look right, click **Finish**.

Pyrus starts a cancellable progress handle called **Importing Seismic Data**. It reports the current stage: writing the geometry and metadata, writing the trace headers with their locations, writing the inlines, applying the lossless compression and creating the visualisation dataset.

<figure>
	<a href="{{ site.url }}/images/Pyrus/segy-import-wizard/segy-import-progress.png" data-lightbox="image-6" data-title="The cancellable Importing Seismic Data progress handle.">
		<img src="{{ site.url }}/images/Pyrus/segy-import-wizard/segy-import-progress.png" alt="The cancellable Importing Seismic Data progress handle."/>
	</a>
	<figcaption><strong>Figure 6: The cancellable Importing Seismic Data progress handle.</strong></figcaption>
</figure>

## What Pyrus Writes

For a 3D volume, the output is one HDF5 file in the project's `seismic` folder, with the original name and an `.h5` extension. The wizard decides 3D from the distinct counts: more than one distinct inline and more than one distinct crossline. Inline and crossline numbers do not have to step by one. Pyrus records the increment it finds in the headers and uses it throughout the cube and its metadata.

The HDF5 file is not a dump of the SEG-Y bytes. Pyrus pads the survey to a complete rectangular inline/crossline grid, with blank traces where the acquisition has holes, and writes:

- a chunked, Zstandard-compressed 32-bit floating-point amplitude dataset;
- an 8-bit amplitude dataset for display, clipped using the survey's RMS amplitude;
- trace coordinate arrays for every inline/crossline intersection;
- geometry and survey metadata, including the sample and line intervals, the line ranges, the map axes and the coordinate reference system.

The chunking is chosen to balance access along inlines, crosslines and time slices. Compression is lossless, so the raw amplitudes are preserved, and the metadata records enough about the original survey that the grid can be reconstructed without going back to the SEG-Y.

The conversion happens once. After that the cube is what Pyrus reads, so the SEG-Y file can stay as the archive copy. The cost of the conversion is disk space and time at the import; TODO: the size of the Volve SEG-Y file, the size of the HDF5 cube after import and the time the import took, so the trade can be judged rather than guessed at.

A 2D line is handled differently. It is rewritten as a true SEG-Y Rev 2.0 file with IEEE floating-point samples, rather than converted to HDF5. The section and its headers are written back out in the new format.

## Checking the Cube

The imported file appears under **Seismic Surveys** in the project explorer. Open it and Pyrus presents it as a **3D Seismic Cube**.

<figure>
	<a href="{{ site.url }}/images/Pyrus/segy-import-wizard/segy-import-viewing.png" data-lightbox="image-7" data-title="The imported cube opened in Pyrus as a 3D Seismic Cube.">
		<img src="{{ site.url }}/images/Pyrus/segy-import-wizard/segy-import-viewing.png" alt="The imported cube opened in Pyrus as a 3D Seismic Cube."/>
	</a>
	<figcaption><strong>Figure 7: The imported cube opened in Pyrus as a 3D Seismic Cube.</strong></figcaption>
</figure>

The first check is arithmetic. The number of inlines and crosslines in the cube should match the distinct counts from the inspector. The second is visual: step through a few inlines and crosslines and confirm that the reflections are continuous in the direction you expect. A cube whose axes are swapped still displays, but the geology runs sideways.

TODO: the Volve cube's inline, crossline and sample counts, so the check can be repeated.

## Where It Goes Wrong

**Wrong byte offsets.** This is the common case. The File Structure panel shows implausible ranges, the distinct counts are tiny or enormous, or the line preview is noise. Change the offset, press Enter, and watch the counts and preview update. The trace header table lets you confirm the value on a single trace first.

**Swapped axes.** If the inline box points at the crossline field, the cube will have the right number of traces and the wrong geometry. The line preview is the giveaway: an "inline" that looks like a crossline, or a survey whose long axis has moved. Swap the two offsets and rebuild the index.

**No geometry gate.** The import wizard does not stop you from clicking **Finish** with a bad geometry. There is no validation step that says the survey is wrong. The checking is yours, which is why the inspector is in the wizard rather than buried in a menu.

**Depth is not the same as time.** Pyrus treats an imported cube as two-way time. A depth volume is not labelled as depth on import, and Pyrus does not write a separate depth cube. Depth display is computed from the time cube through the velocity model. If you are importing depth-migrated data, be aware of that before you start interpreting depths from it. TODO: confirm how a depth SEG-Y should be handled in the current release.

## What I Learned

1. The trace header is the data model. Everything the importer needs to know about the survey is in those 240 bytes, and the byte offsets are the key to reading them.
2. Looking at the geometry before conversion is worth the extra minute. A wrong inline offset is much easier to see in a line preview than in a finished cube.
3. Counting distinct inline and crossline numbers is a simple way to tell 2D from 3D, but it is not a validation. The user still has to recognise a swapped axis.
4. Converting once to a chunked, compressed HDF5 cube buys fast access to lines and slices afterwards. The SEG-Y file stays as the archive; the HDF5 file is the working copy.
5. Pyrus does not hide the awkward parts. The byte offsets, the header tables and the line preview are all in front of you. That is more honest than a one-click import that quietly guesses.

## References

- Equinor. 2018. Disclosing all Volve data. [https://www.equinor.com/news/archive/14jun2018-disclosing-volve-data](https://www.equinor.com/news/archive/14jun2018-disclosing-volve-data).
- Society of Exploration Geophysicists. 2017. SEG-Y rev 2.0 Data Exchange Format. SEG Technical Standards Committee.
- The HDF Group. Hierarchical Data Format, version 5. [https://www.hdfgroup.org/solutions/hdf5/](https://www.hdfgroup.org/solutions/hdf5/).
