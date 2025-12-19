# AWS Cloud Fun Facts Generator (GenAI-Powered)

A serverless cloud application built on AWS that generates random cloud computing facts and enhances them using Generative AI for a witty and engaging user experience.

---

## 🚀 Features
- Serverless backend using AWS Lambda
- REST API exposed via Amazon API Gateway
- Cloud facts stored in Amazon DynamoDB
- Generative AI integration using Amazon Bedrock (Anthropic Claude)
- CORS-enabled API for frontend access
- Cost-efficient and scalable architecture

---

## 🏗️ Architecture Overview
Client → API Gateway → AWS Lambda  
AWS Lambda → DynamoDB (facts storage)  
AWS Lambda → Amazon Bedrock (GenAI rewriting)

---

## 🧠 Generative AI
This project uses **Anthropic Claude (Haiku)** via **Amazon Bedrock** to rephrase cloud facts into short, witty, and engaging sentences.

---

## 🛠️ Technologies Used
- AWS Lambda
- Amazon API Gateway
- Amazon DynamoDB
- Amazon Bedrock (Anthropic Claude)
- AWS IAM
- Python (Boto3)

---

## 📦 Sample API Response
```json
{
  "fact": "Over 90% of Fortune 100 companies use AWS — even billion-dollar giants trust the same cloud that stores your selfies ☁️"
}
