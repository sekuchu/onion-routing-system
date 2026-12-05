# PROJECT TECHNICAL SPECIFICATION

**Project Name:** Onion Routing Network Communication System

## Overview

The project aims to implement a simplified Onion Routing system that enables secure client-server communication through multiple intermediary network nodes using layered encryption.

Onion Routing is a communication technique in which a message is encrypted multiple times on the client side before transmission. Each intermediary node removes exactly one layer of encryption before forwarding the message to the next node, without having access to the complete message content or the entire communication route.

## Core Technologies and Methods

### 1. Non-blocking Communication

Network nodes and the server application implement non-blocking communication, allowing multiple simultaneous connections to be processed. Each node operates as an intermediary server, receiving messages from the previous node, processing them, and forwarding them to the next node along the predefined communication route.

Nodes maintain information only about their immediate forwarding destination and do not have access to the complete communication path.

### 2. Data Encryption and Decryption

Before transmission, the client applies multiple layers of encryption to the message. Each encryption layer corresponds to an individual intermediary node in the route, as well as the final destination server.

Network nodes do not apply additional encryption. Instead, each node removes only its corresponding encryption layer upon receiving a message and forwards the remaining encrypted payload to the next node.

This mechanism implements the fundamental principle of Onion Routing.

### 3. Cryptographic Algorithms

The system utilizes cryptographic algorithms available through the `System.Security.Cryptography` namespace, including AES and RSA.

These algorithms are used to implement symmetric and asymmetric encryption within the communication process. The encryption architecture and key management mechanisms are designed to support the intended functionality of the system.

### 4. Communication Management

Communication takes place through a predefined sequence of intermediary network nodes. Each node maintains information only about the next destination in the chain.

Once the message reaches the server, all encryption layers have been removed, allowing the server to process the original message.

The server can also generate a response that travels back to the client through the same communication route in reverse order, with appropriate encryption layers applied along the way.

## System Architecture and Workflow

The system consists of three main components:

- **Client Application:** Initiates communication, defines the server destination, selects intermediary nodes, and performs multi-layer message encryption.
- **Network Nodes:** Act as intermediary servers, removing their respective encryption layers and forwarding messages to the next destination.
- **Server Application:** Receives fully decrypted messages, processes incoming requests, and generates responses.

### Message Transmission

1. The client establishes a communication route by selecting the destination server and defining the number and order of intermediary nodes.
2. The client prepares the message and applies multiple encryption layers according to the selected route.
3. The encrypted message is transmitted to the first intermediary node.
4. Each node removes its corresponding encryption layer and forwards the remaining payload to the next node.
5. The final node forwards the decrypted message to the destination server.
6. The server processes the message and optionally generates a response.
7. The response is encrypted and transmitted back to the client through the same route in reverse order.

## Project Objective

The objective is to develop a functional, modular Onion Routing implementation that demonstrates layered encryption, decentralized message forwarding, and secure client-server communication through intermediary network nodes.
