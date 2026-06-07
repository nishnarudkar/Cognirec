# Cognirec

**Understand talent. Don't just match keywords.**

Cognirec is an AI-powered candidate discovery and ranking platform designed to identify the best-fit candidates for a job role by understanding experience, skills, career progression, recruiter engagement signals, and semantic alignment with job requirements.

Unlike traditional ATS systems that rely heavily on keyword matching, Cognirec combines semantic retrieval, feature engineering, behavioral intelligence, and explainable ranking to emulate how experienced recruiters evaluate talent.

## Key Features

* Semantic candidate-job matching using transformer embeddings
* Hybrid ranking engine combining skills, experience, and behavioral signals
* Candidate fit scoring with explainable recommendations
* Detection of low-quality and misleading candidate profiles
* Recruiter-focused candidate discovery workflow
* Scalable architecture capable of processing 100,000+ candidate profiles
* Interactive dashboard for candidate search and ranking

## Architecture

Job Description → Semantic Retrieval → Feature Extraction → Behavioral Signal Analysis → Hybrid Ranking Engine → Explainable Candidate Recommendations

## Tech Stack

* Python
* FastAPI
* Sentence Transformers
* Scikit-learn
* Pandas
* NumPy
* React / Next.js (Frontend)
* PostgreSQL
* Docker

## Problem Statement

Traditional recruiting systems often fail to identify high-quality candidates because they rely primarily on keyword matching. This project addresses that challenge by building an AI system that evaluates candidates holistically and produces recruiter-trustworthy rankings based on both profile information and behavioral engagement signals.

## Dataset

The project was developed as part of the Redrob Intelligent Candidate Discovery & Ranking Challenge and is designed to rank candidates against real-world job descriptions using semantic understanding and intelligent scoring methodologies.

## Future Enhancements

* Learning-to-Rank models
* Cross-Encoder reranking
* Recruiter feedback loops
* Personalized ranking models
* Multi-role candidate recommendation engine
