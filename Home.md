Welcome to the Full-Length-RNA-Analysis-Best-Practice wiki!

# MTZL protocol in detail
As we know, PacBio SMRT cell contain about one million ZMW. In generally, each ZMW product one effective transcript, theoretically, we can maximumly get one million transcripts in one SMRT cell, but in the real world, due to the loading efficiency and polymerase activity, we just can get about 0.2~0.3 million transcripts in one SMRTcell, this is the major limit for its widespread use in gene and isoform level quantification.   
Here, we provide an innovated and patented library construction protocol, which can sequence multi-transcripts in one ZMW. Specifically, it can yield up to ~1 million full-length transcripts in one SMRT cell using V2.1 chemistry, using V3.0 chemistry, we already can yield ~2.6 million high quality full-length transcripts in one SMRT cell. This is an exciting results for PacBio IsoSeq users we believe.   
![image](https://github.com/shizhuoxing/Full-Length-RNA-Analysis-Best-Practice/blob/master/image/MTZL_protocol.png)

![image](https://github.com/shizhuoxing/Full-Length-RNA-Analysis-Best-Practice/blob/master/image/yield.png)

![image](https://github.com/shizhuoxing/Full-Length-RNA-Analysis-Best-Practice/blob/master/image/gene_expression_correlation.png)

# Full length polyA tail detection
Poly(A) length correlates with mRNA half-life. Widespread uridylation and guanylation at the downstream of poly(A) tail, implicate their generic roles in mRNA stability control. Full-length polyA tail is a potent tool to dissect dynamic control of mRNA turnover and translational control, and to discover unforeseen features of RNA cleavage and tailing.
![image](https://github.com/shizhuoxing/Full-Length-RNA-Analysis-Best-Practice/blob/master/image/tailseq.png)
**(ref:TAIL-seq: genome-wide determination of poly(A) tail length and 3' end modifications. Chang H, Lim J, Ha M, Kim VN. Mol Cell. 2014 Mar 20; 53(6):1044-52.)**   

PacBio official protocol use 27bp oligo dT primer. Theoretically, only ~30 polyA tail can be detected.
![image](https://github.com/shizhuoxing/Full-Length-RNA-Analysis-Best-Practice/blob/master/image/full_polya_protocol.png)
We developed a new protocol taht can detect full-length polyA tail.
![image](https://github.com/shizhuoxing/Full-Length-RNA-Analysis-Best-Practice/blob/master/image/polya_length_plot.png)
As above figure shows that PacBio official protocol just can detect median ~30bp polyA tail, in contrast, our new protocol is able to detect longer polyA tail.

# Interpretation for analysis result
### step1 get raw data statistics
Raw data statistics produce PolymeraseReads and SubReads basic statistics information and plot they read length distribution.   
An example of statistics table is listed below: 
```
$ cat PolymeraseReads.stat.xls
ReadsType        Total Reads    Total Base(GB)    MaxLength(bp)    MeanLength(bp)    N50 Length(bp)
PolymeraseReads  494390	        11.90	          125567	   24060.59	     48903

$ cat SubReads.stat.xls
ReadsType        Total Reads    Total Base(GB)    MaxLength(bp)    MeanLength(bp)    N50 Length(bp)
SubReads         8749094	11.23	          80945	           1283.56	     1643
```
After this step we can find tow pdf file `PolymeraseReads.length.pdf` and `SubReads.length.pdf`, here is an example: 
![image](https://github.com/shizhuoxing/Full-Length-RNA-Analysis-Best-Practice/blob/master/test/PolymeraseReads.length.png)
![image](https://github.com/shizhuoxing/Full-Length-RNA-Analysis-Best-Practice/blob/master/test/SubReads.length.png)
