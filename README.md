# AWS G5 vMix Setup for São Paulo

Quick deployment guide for setting up vMix on AWS G5.4xlarge instances in the São Paulo region (sa-east-1).

## What's Included

- **[vmix_g5_saopaulo_setup.md](./vmix_g5_saopaulo_setup.md)** - Complete installation guide with optimized GPU performance
- **[connect.dcv](./connect.dcv)** - NICE DCV connection file template

## Overview

This repository provides a streamlined setup process for running vMix video production software on AWS G5 instances with:

- NVIDIA GRID drivers for professional video workloads
- NICE DCV for remote desktop access
- GPU performance optimization for real-time video processing
- Windows Server 2022 configuration

## Quick Start

1. Launch G5.4xlarge instance in sa-east-1 with Windows Server 2025
2. Follow the step-by-step guide in **[vmix_g5_saopaulo_setup.md](./vmix_g5_saopaulo_setup.md)**
3. Use **[connect.dcv](./connect.dcv)** template for client connections

## Requirements

- AWS Account with EC2 permissions
- IAM role with AmazonS3ReadOnlyAccess
- NICE DCV client on local machine

## Instance Specifications

- **Instance Type**: g5.4xlarge (NVIDIA A10G GPU, 24GB VRAM)
- **Storage**: 500GB gp3 with 3000 IOPS
- **Region**: sa-east-1 (São Paulo)
- **OS**: Windows Server 2025

Perfect for professional video production, live streaming, and real-time video processing workloads.
