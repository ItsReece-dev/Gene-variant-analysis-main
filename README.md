I built a web application that predicts how likely specific DNA mutations are to cause diseases, also known as variant effect prediction. The project uses the Evo2 large language model, a state-of-the-art AI designed for biological sequence analysis, to predict the pathogenicity of single nucleotide variants (SNVs) with remarkable accuracy.

For the backend, I deployed a Python FastAPI server on an H100 serverless GPU using Modal, which handles all variant analysis requests. The backend exposes a clean and efficient API endpoint that processes input mutations and returns AI-driven pathogenicity predictions in real time.

The web interface allows users to select a genome assembly, browse chromosomes, or search for specific genes such as BRCA1. Each gene’s reference sequence can be viewed directly in the app. Users can either input their own mutations or select from a list of known variants to compare the Evo2 model’s predictions (pathogenic or benign) against verified ClinVar classifications.

The frontend was built with Next.js, React, TypeScript, Tailwind CSS, and Shadcn UI, following the T3 Stack for a clean, modern, and performant design. The app is fully responsive, offering a smooth experience across desktop and mobile devices.


 Key Features

 Evo2 model for variant effect prediction

 AI-based pathogenicity predictions for single nucleotide variants

 Comparison between Evo2 predictions and ClinVar classifications

 Confidence scoring for predictions

 Genome assembly selector (e.g., hg38)

 Gene search and chromosome browsing (e.g., BRCA1)

 Full reference genome viewing via UCSC API

 Integration with NCBI ClinVar/E-utilities for variant data

 Python FastAPI backend deployed on Modal

 GPU-accelerated (H100) variant analysis

 Responsive Next.js web app

 Modern UI designed with Tailwind CSS and Shadcn UI
