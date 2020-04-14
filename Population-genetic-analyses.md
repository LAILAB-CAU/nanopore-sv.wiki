## 计算LD

1、先将vcf 文件利用vcftools 转为 ped 和 map 格式 vcftools --vcf *.vcf --plink --out *

2、将mapw文件格式修改一下能够被plink1.07识别

3、利用plink 计算LD 代码如下

plink --file * --r2 --out * --ld-window 10000 --ld-window-kb 200 --ld-window-r2 0 --map3 --noweb

plink help 文件http://zzz.bwh.harvard.edu/plink/ld.shtml

4、计算得到每个SNP与其他SNP的LD,将100bp内的LD取平均值

5、作图


## LD decay
 ```
 Input file: 
 Output file: Average_output_DEL.out.1000.vcf.unique.chromosome.vcftools.modify.ld.txt
    Distance(bp)	Average_R2
    0	0.032718450507455
    100	0.0348902858627838
    200	0.0549190959311831
 ```
 - vcf file filtering, CRITERIA USED?
 - Covert .vcf file to ped 和 map format 
     ```
     vcftools --vcf *.vcf --plink --out *
     ```
 - Modify .mapw file so that it can be recognized by plink1.07
 - LD calculation, obtain the pairwise LD between SNPs
    ```
    plink --file * --r2 --out * --ld-window 10000 --ld-window-kb 200 --ld-window-r2 0 --map3 --noweb
    ```
    Check plink help page at http://zzz.bwh.harvard.edu/plink/ld.shtml
 - Take an average of LD values of SNPs within 100bp