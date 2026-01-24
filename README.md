# coding-
Final draft of the work formulated in Session 1
Exe1) 
573.661 sequences
The E-value is the expected number of alignments with a score equal to or better than that observed by pure chance in the search space. In BLAST, the E-value grows approximately proportionally to the size of the database (in practice, to the total number of residues and the effective search space).
With the same query and the same score, larger database (more sequences/residues) is equal to Higher E-value (less significant) and smaller database supposes Lower E-value (more significant).
Exe2)
# BLASTP search: protein sequences against the UniProtKB/Swiss-Prot BD
blastp -query test.faa -db uniprot_sprot -out test.faa.blast
BLAST searches were performed using BLASTP and BLASTN with a pre-formatted UniProtKB/Swiss-Prot database. The output of each search was redirected to separate files using the -out option, generating the files test.faa.blast and test.fna.blast. To facilitate subsequent analysis, the results were obtained in standard tabular format (outfmt 6).
Exe3)
Format 0 (-outfmt 0) = “pairwise” (pairwise alignment, readable text). It is a descriptive and human-readable format, non-tabular and non-structured, designed for visual inspection.
Query  1    MVLSPADKTNVKAAWGKVGAHAGEYGAEALERMFLSFPTTKTYFPHF
             |||||||||||||||||||||||||||||||||||||||||||||||
Sbjct  1    MVLSPADKTNVKAAWGKVGAHAGEYGAEALERMFLSFPTTKTYFPHF
Query  51   DLSHGSAQVKGHGKKVADALTNAVAHVDDMPNALSALSDLHAHKLRVDP
             |||||||||||||||||||||||||||||||||||||||||||||||
Sbjct  51   DLSHGSAQVKGHGKKVADALTNAVAHVDDMPNALSALSDLHAHKLRVDP
Query  101  ELDKLKHGATVLTALGGILKKKGHHEAEIKPLAQSHATKHKIPIKYLEF
             |||||||||||||||||||||||||||||||||||||||||||||||
Sbjct  101  ELDKLKHGATVLTALGGILKKKGHHEAEIKPLAQSHATKHKIPIKYLEF

Exe4)
Yes, there are significant differences between the results of BLASTP and BLASTN. The BLASTP search, based on protein sequences, provides longer, more specific, and biologically relevant alignments, with lower E values and better functional identification. In contrast, BLASTN, working at the nucleotide level, exhibits lower evolutionary sensitivity, more noise, and shorter alignments, with less significant E values. This is due to the greater evolutionary conservation of proteins compared to DNA sequences.
Exe5)
The profile.out file contains the profile information generated during a profile-based search (e.g., PSI-BLAST). It includes the position-specific scoring matrix (PSSM), derived from multiple homologous sequence alignments, as well as conservation data, amino acid frequencies, and statistical parameters. This profile represents an evolutionary model of the protein family and allows for the detection of distant homologies that are not detectable by conventional direct alignments.
Exe6)
EXE6 - Informe breve de resultados (HMMER)
========================================

Datos del análisis
------------------
1) Selección de secuencias:
   - Búsqueda BLASTP (test.faa vs uniprot_sprot)
   - Umbral solicitado: bitscore > 200 (no se obtuvieron hits)
   - Umbral aplicado: bitscore > 20 (19 secuencias)
   - FASTA generado: hits_bitscore_gt200.faa

2) Alineamiento múltiple:
   - Herramienta: Clustal Omega
   - Formato: Stockholm
   - Archivo: hits_gt20.sto

3) Construcción del HMM:
   - Herramienta: hmmbuild
   - Archivo: hits_gt20.hmm

4) Análisis del HMM:
   - Herramienta: hmmscan
   - Base analizada: subconjunto de secuencias relevantes
   - Tabla de resultados: hits_gt20.tbl

Número total de coincidencias detectadas: 17

Top 15 coincidencias (ordenadas por E-value):

E-value		Score	Target
------		-----	------
6.00e-195	636.1	hits_gt20
1.10e-148	483.1	hits_gt20
2.70e-115	372.8	hits_gt20
2.90e-114	369.4	hits_gt20
2.00e-113	366.6	hits_gt20
2.60e-113	366.2	hits_gt20
3.20e-113	365.9	hits_gt20
3.20e-108	349.4	hits_gt20
1.40e-64	205.1	hits_gt20
1.30e-56	178.8	hits_gt20
3.30e-51	160.9	hits_gt20
5.20e-48	150.3	hits_gt20
7.60e-48	149.8	hits_gt20
7.60e-48	149.8	hits_gt20
5.10e-46	143.8	hits_gt20

Exe7)
 Tipo	Base	ID	Proteína/Dominio	Inicio (aa)
PDB	PDB	4LDU_A	ARF5 – Auxin response factor 5 (DNA-binding TF)	346
PDB	PDB	4LDV_A	ARF1 – Auxin response factor 1 (DNA-binding TF)	346
PDB	PDB	8OJ2_A	ARF – Auxin response factor	346
PDB	PDB	4CHK_H	ARF5 – dominio PB1	123
Pfam	Pfam-A	PF06507.19	ARF_AD – Auxin response factor ancillary domain	78
