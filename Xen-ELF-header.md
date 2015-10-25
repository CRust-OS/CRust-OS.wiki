Xen images are (typically?) ELF files. When loading an image, Xen looks for a special program header. 
Here is some information I've gathered:

* [ELF header names are not included in the output file.](https://sourceware.org/binutils/docs/ld/PHDRS.html#PHDRS)
* [ELF headers can be associated with sections.](https://sourceware.org/binutils/docs/ld/Output-Section-Phdr.html#Output-Section-Phdr)
* [ELF headers of type `PT_NOTE` associate with sections that follow a particular format - basically a key-value list.](http://www.netbsd.org/docs/kernel/elf-notes.html#note-creation)
* [The "key" part of "key-value list"  is usually the vendor name.](http://www.sco.com/developers/gabi/latest/ch5.pheader.html#note_section)
* [Xen expects a section named `.note.Xen` associated with a header of type `PT_NOTE`, with the note entry named Xen.](http://wiki.xenproject.org/wiki/X86_Paravirtualised_Memory_Management#Start_Of_Day)
* [On the other hand, the `.note.Xen` bit might not be actually part of the spec.](http://lists.xen.org/archives/html/xen-devel/2013-01/msg02394.html)
* [Xen expects a very specific set of entries in the `.note.Xen` section.](http://xenbits.xen.org/docs/4.3-testing/hypercall/include,public,elfnote.h.html)

TODO: `PT_NOTE` key-value records have a `type` field. What goes in there?

[My question to the mailing list.](http://lists.xenproject.org/archives/html/xen-devel/2015-10/msg02643.html) Full of inaccuracies.