About the nomenclature of MPEG standards
----------------------------------------

There are a number of MPEG standard sets, from older to recent:

* MPEG-1 (ISO/IEC 11172)
* MPEG-2 (ISO/IEC 13818)
* MPEG-4 (ISO/IEC 14496)

Each of these standards is divided into "parts" that act as standards of their own. Each part defines a concrete matter, whilst the standard set scope is much broaded.

For instance, MPEG-1 is decomposed in:

* MPEG-1 Part 1: Systems
* MPEG-1 Part 2: Video
* MPEG-1 Part 3: Audio

The first one explains the `.mpg` container format. The second one explains a video format derived from H.261 that is used with it, and so on.

Sometimes, parts introduce profiles and/or layers. Regardless of the term used, they both serve to limit the burden of implementors, specially for low power hardware. For instance, MPEG-1 Part 3 introduced three layers, each one defining a different audio compression format:

* MPEG-1 Part 3 Layer I. Format for very limited hardware, rapidly became obsolete. Used to use the extensions `.mp1` or `.m1a`.
* MPEG-1 Part 3 Layer II. Similar to Layer I, with greater compression. Obsolete. Used the extensions `.mp2` or `.m2a`.
* MPEG-1 Part 3 Layer III. A different, more efficient but with greater requirements audio format, it's the very MP3 we still use today. It uses the extension `.mp3`, of course.

Note the extensions are quite arbitrary and often ambiguous. `.mpg` may refer to the MPEG-1 Part 1  video container, MPEG-2 Part 1 (a more recent version of the format) or any of the previous audio formats. 

Even if the extension includes a number, the number does not always mean the same thing. The most notable case of this is `.mp4` vs `.mp3`. `.mp4` is used nowadays exclusively with MPEG-4 Part 14, which is a container format, the number refers to the version of the standard set. On the other hand, in `.mp3` the number refers to the audio layer... In fact, they are so different that `.mp3` files are uncontainerized elementary streams.

*Bonus fact*: Did you ever wonder why tagging MP3 files has so many compatibility problems and competing formats? Well, it is because tagging is usually a responsibility of the container... and we have no such thing in MP3 files. The tagging formats used with MP3 (ID3v1, ID3v2 and APE) all exploit some specific features of its data stream, mainly that it's a synchronizing stream where data is skipped until a know MP3 frame header is found.

The MP4 container format standards
----------------------------------

The MP4 container format is heavily based in the QuickTime container format. This is the reason they are demuxed with `qtdemux` in GStreamer: The differences are small enough they can be handled in the same demuxer. This does not mean that players that handle one necessarily should be able to handle the other though.

There have been actually three container formats defined in MPEG-4:

* Following the convention of previous standards sets, ISO/IEC 14496-1:1999 (Systems) defined a container format. It has been since withdrawn.
* The same standard was revised in 2001 (ISO/IEC 14496-1:2001), replacing the container format with a new one based on QuickTime, sometimes called "MP4 version 1".
* Shortly thereafter, the previous version was revised and split into ISO/IEC 14496-14:2003, sometimes called "MP4 version 2", which has been revised to this day.

Furthermore, in 2004, MP4 was generalized into ISO Base Media File Format (ISO BMFF). 3GPP and 3GPP2 are two container formats that emerged from this new BMFF but are not MP4. 

As a consequence of this trajectory and a desire of separation of concerns, there are several standards defining the MP4 format that may be of relevance.

* ISO/IEC 14496-12 (ISO Base Media File Format) is the most important one. It defines the layout of the container and most of the boxes that can be used with it. (Freely available)
* ISO/IEC 14496-14 (MP4 File Format) is a short document describing the few differences between ISO BMFF files and MP4 files. It also defines a few MP4-specific boxes: `iods`, `esds`, `mp4a`, `mp4v`, `mp4s` and `stsd`.
* ISO/IEC 14496-1 (Systems) explains the buffering model, the timing model and a metadata format known as *Object Description Framework* used in MP4.
* ISO/IEC 14496-10 (Advanced Video Coding or AVC) documents a video compression format identical to H.264. (Freely available)
* ISO/IEC 14496-15 (Advance Video Coding file format) adds additional requirement to ISO BMFF files containing AVC video. In particular, it describes the following boxes: `avc1` (mandatory), `avcC` (mandatory), `btrt` (recommended for streaming) and `m4ds` boxes.
* ISO/IEC 14496-2 (Visual) defines an older video compression format heavily based on H.263. It was widely used before H.264 became popular. The famous DivX and Xvid codecs both compressed video to this format.
* [MSE ISO BMFF Byte Stream Format](https://www.w3.org/TR/mse-byte-stream-format-isobmff/) defines some welcome limitations on the format of MP4 files being used with MSE and details how certain processes required by MSE will be carried out with these files.

A few MPEG standards are freely available here: http://standards.iso.org/ittf/PubliclyAvailableStandards/index.html The rest are sold by ISO in an individual basis.

[Wikipedia has a very nice table with all the MPEG-4 standards.](https://en.wikipedia.org/wiki/MPEG-4#MPEG-4_Parts)

Non fragmented vs fragmented vs segmented MP4
---------------------------------------------

Fragments and segments are not the same thing, but ISO BMFF Bytestream for MSE requires them to have a 1:1 mapping. This actually makes sense though, as it makes streaming easier.

Concerning ISO BMFF (or MP4) files in general, not only the subset of those files used in MSE, they may be:

 a) Not fragmented nor segmented. This is the most common case.

 b) Fragmented. MP4 fragments were introduced so that video camera devices could record and play very long sequences without worrying about the `moov` box growing so much it collided with the `mdat` box and ensuring that if the power is lost, the video could still be played until the current fragment.

  c) Fragmented and segmented. The idea here is that ordered sets of fragments, named "segments" **can** be extracted from the original file. The word *can* makes it a bit more confusing, as segments can be in separate `.m4s` files or all in the same `.mp4` file.

Note: In an otherwise helpful [MP4Box blog post](https://gpac.wp.imt.fr/2011/02/02/mp4box-fragmentation-segmentation-splitting-and-interleaving/) it is claimed that <del>«Segmentation often implies fragmentation but not necessarily»</del>. This is not true, at least for MP4. ISO/IEC 14496-12:2012 states clearly in the *terms* section (3.1.17) that segments contain either a `moov` box and its associated boxes or one or move *movie fragments* with their associated boxes.

Non fragmented MP4
------------------

When a film is not fragmented, a per-track index of all audio and video frames is stored in `moov/trak/mdia/minf/stbl/{stts,ctts,stss,stsc,stsz,stco}`. Every track has a single one of these boxes. It's a bit confusing because every one of these boxes encodes different but related pieces of data and all of them compress tables with RLE, which makes the spec harder to understand; but the basic idea is that the player reads them when it opens the file and this way it can know for each frame its DTS, CTS, whether it is a sync frame, its size in bytes and its offset within the file (!).

*Note about RLE (1):* RLE (Run-length encoding) is a simple compression method that works like this: Suppose you have a large array of values (these values may be bytes, 32-bit integer or whatever you want) but many values stored contiguously are equal. With RLE, instead of repeating the same values all over the array, you store an array of compressed entries instead, each consisting of a single value and a header saying how many items share the same value. The ISO BMFF spec uses this technique very extensively when encoding tables, so watch for it.

*Note about RLE (2):* In order for RLE to work with some tables, often fields are modified to use delta encoding. For instance, instead of storing a list of DTS', a table may encode the difference between the DTS of the frame referred by that entry and the previous one. That way, in the most common case where every frame has the same duration the table is reduced to a single RLE compressed entry. Watch for this too when reading the spec.

*Note about RLE (3):* RLE is a general compression schema that may be implemented in several equivalent ways. Although most compressed tables in ISO BMFF use a field specifying how many entries have the same value (e.g. `sample_count` in `stts`), a few other tables specify instead the index of the first different element (e.g. `first_chunk` in `stsc`).

Making the tables more compressed at the expense of making the index more confusing, the format establishes that frames are stored in *chunks* within the file. Frames within the same chunk are stored contiguously (with zero-byte separation).

Finally, these are the mappings defined by each of the boxes. Note that you still need to read the spec if you want to make sense of the fields within these boxes, but having this list handy will serve as a hint of where and what you should be looking for.

| Box type         | Section in spec                | Mapping                                                                                                                 |
|------------------|--------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| `stco` or `co64` | Chunk Offset Box               | number of chunk ➝ absolute position of the chunk within the file                                                        |
| `stts`           | Decoding Time to Sample Box    | number of frame ➝ delta DTS                                                                                             |
| `ctts`           | Composition Time to Sample Box | number of frame ➝ (CTS − DTS)                                                                                           |
| `stss`           | Sync Sample Box                | number of frame ➝ whether it is a sync frame                                                                            |
| `stsc`           | Sample To Chunk Box            | number of frame ➝ number of chunk, index inside the chunk (e.g if it's the first, second, etc. frame within that chunk) |
| `stsz` or `stz2` | Sample Size Box                | number of frame ➝ size of the frame in bytes                                                                            |

These boxes allow applications to find frames and perform efficient skipping without needing to know anything about the contained video format.
