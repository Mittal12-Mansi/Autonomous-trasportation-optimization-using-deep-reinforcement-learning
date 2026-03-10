# Autonomous-trasportation-optimization-using-deep-reinforcement-learning

A Deep Reinforcement Learning system that controls traffic signals in a real-world SUMO simulation of Bhopal city, achieving a 69.2% reduction in vehicle waiting time.

Overview • Results • Installation • Usage • Architecture • Project Structure

📌 Overview
Urban traffic congestion causes massive delays, fuel waste, and pollution. Traditional fixed-time traffic signals cannot adapt to real-time conditions. This project trains a PPO (Proximal Policy Optimization) agent to dynamically control traffic signal timing in a high-fidelity SUMO simulation of the Bhopal city road network.
The agent observes real-time traffic conditions at 10 key intersections and learns to switch signal phases to minimize vehicle waiting times and maximize throughput — all without any hand-coded rules.

Key Highlights
🗺️ Real road network — Bhopal city imported from OpenStreetMap
🚗 2,587 vehicles simulated across 543 signalized intersections
🤖 PPO agent trained using Stable-Baselines3 + custom Gymnasium environment
📉 69.2% reduction in average vehicle waiting time
📈 +2.2% improvement in average vehicle speed
