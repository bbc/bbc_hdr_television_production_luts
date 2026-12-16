# SMPTE ST2136-10 BETA CLFs

## Warning

SMPTE published SMPTE ST 2136-10 in November 2026.  We have created two CLF files for implementation tests.  They have been tested against an implementation based on [OpenColorIO](https://opencolorio.org/) but until successfully tested against independent implementations will remain in Beta and are not to be used in broadcast applications.

## Descritpion

The CLF files all comply with the relevant [SMPTE ST2136-1](https://smpte.io/doc/st2136-1/) and [SMPTE ST 2136-10](https://smpte.io/doc/st2136-10/) schema definitions and are generated from the original [BBC Cube LUT files](https://github.com/bbc/bbc_hdr_television_production_luts/tree/main/LUT_files/CUBE_LUT_files/BBC_LUT_Release_v1-8_Grouped_2026-09-16/Primary_Conversions_Live_Production_Type_III_Headroom).  They should pass the tests listed in the relevant sections of the [v1.8 Release guidelines](https://github.com/bbc/bbc_hdr_television_production_luts/blob/main/Documentation/BBC_HDRTV_HLG_LUT_Release_Notes_v1-8.pdf).  As defined in SMPTE ST 2136-10, there are optional input and output scaling processing nodes which are only used when full range input or output is in use.  Implementations will need to have a decision process to decide whether input and output scaling will need to be applied or not. The LUT values are based on 10-bit narrow-range mathematics and should be scaled for other bit-depths as defined in the specification.

To aid with implementation of user interfaces, we have used a translation tool to generate CLF operation descriptions, input and output descriptions and keyword lists in English, German, French and Spanish.  ***These have not been checked by native speakers!***

Please test against your implementation and list any problems in the issues tracker.
