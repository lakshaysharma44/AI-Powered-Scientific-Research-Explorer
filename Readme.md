AI-Powered Scientific Research Explorer

An end-to-end Intelligent Information Retrieval and Semantic Recommendation pipeline built to ingest, analyze, and query massive scientific literature datasets. This project transforms raw text corpus data into a high-performance, context-aware discovery network using dense vector representations and spatial indexing.


Key Features

Semantic Search Vector Index: Leverages a dense sentence transformer to map paper abstracts into a 384-dimensional continuous vector space, allowing for true natural-language conceptual searching via Facebook AI Similarity Search.

Generative Text Summarization: Direct architectural integration of a fine-tuned BART Conditional Generation model to parse dense scientific abstracts into clear, concise executive summaries.

Unsupervised Document Clustering: Employs K-Means Clustering across the entire embedding space to automatically discover and map latent categorical sub-topics without manual labeling.

Semantic Recommendation Engine: Features an Item-to-Item Content-Based Filtering network. By utilizing spatial Nearest Neighbor Retrieval, users can input a target paper index to instantly discover mathematically and contextually correlated research.

Interactive Runtime Layer: Built with an active input system to allow dynamic, user-driven tuning of recommendation volume and source target index points on the fly.


Architecture and Tech Stack

Core Language: Python 3

Data Manipulation: Pandas, NumPy

Vector Database and Indexing: FAISS Flat Inner Product

Embedding Model: SentenceTransformers all-MiniLM-L6-v2

Generative Model: BART Large CNN

Machine Learning Ecosystem: Scikit-Learn K-Means Clustering

Dataset Source: ML-ArXiv-Papers via Hugging Face Datasets


Project Workflow

Ingestion and Pruning: Ingests over 117,000 ArXiv publications, filtering down to a highly targeted, optimized subset of 15,000 papers.

Structural Preprocessing: Merges title and abstract metadata into localized paper text features while handling structural newlines and string stripping.

Embedding Generation: Encodes textual semantics into precise, normalized continuous vectors.

Spatial Mapping: Deploys a flat L2-normalized vector space index using FAISS to support instant metric similarity computation.

Downstream Inference: Feeds isolated targets into independent keyword extraction pipelines and abstractive transformer summarizers.