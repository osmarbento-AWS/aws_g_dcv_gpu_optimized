# vMix G5.4xlarge Setup - São Paulo (sa-east-1)

Quick installation guide for vMix on AWS G5 instances with optimized GPU performance.

## Prerequisites
- AWS Account with EC2 permissions
- IAM role with AmazonS3ReadOnlyAccess policy

## Instance Setup

### 1. Launch G5.4xlarge Instance
- **Region**: sa-east-1 (São Paulo)
- **AMI**: Windows Server 2022 Base
- **Instance Type**: g5.4xlarge
- **Storage**: 500GB gp3 (3000 IOPS recommended)
- **IAM Role**: Create and attach role with AmazonS3ReadOnlyAccess policy
- **Security Group**: RDP (3389) + NICE DCV ports (8443)

**Important**: Ensure IAM role is properly attached to instance. If you get AWS credentials errors, stop the instance, modify the IAM role attachment, and restart.

### 2. Initial Windows Configuration
```powershell
# Configure Windows Firewall for NICE DCV
New-NetFirewallRule -DisplayName "NICE DCV HTTPS" -Direction Inbound -Protocol TCP -LocalPort 8443 -Action Allow
New-NetFirewallRule -DisplayName "NICE DCV UDP" -Direction Inbound -Protocol UDP -LocalPort 8443 -Action Allow

# Disable IE Enhanced Security
$AdminKey = "HKLM:\SOFTWARE\Microsoft\Active Setup\Installed Components\{A509B1A7-37EF-4b3f-8CFC-4F3A74704073}"
Set-ItemProperty -Path $AdminKey -Name "IsInstalled" -Value 0
```

### 3. Install NVIDIA GRID Drivers
```powershell
# Install AWS CLI
msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi /quiet

# Install AWS PowerShell module
Install-Module -Name AWS.Tools.S3 -Force -AllowClobber

# Download GRID drivers from AWS S3 (requires IAM role with S3ReadOnlyAccess)
$Bucket = "ec2-windows-nvidia-drivers"
$KeyPrefix = "latest"
$LocalPath = "$home\Desktop\NVIDIA"
$Objects = Get-S3Object -BucketName $Bucket -KeyPrefix $KeyPrefix -Region us-east-1
foreach ($Object in $Objects) {
    $LocalFileName = $Object.Key
    if ($LocalFileName -ne '' -and $Object.Size -ne 0) {
        $LocalFilePath = Join-Path $LocalPath $LocalFileName
        Copy-S3Object -BucketName $Bucket -Key $Object.Key -LocalFile $LocalFilePath -Region us-east-1
    }
}

# Install the driver manually
# Navigate to C:\Users\Administrator\Desktop\NVIDIA\latest
# Double-click the .exe file to install
# Follow the installation wizard and reboot when prompted
```

### 4. Optimize GPU Performance
```powershell
# Navigate to NVIDIA driver folder
cd "C:\Windows\System32\DriverStore\FileRepository\nvgridsw_aws.inf_*\"

# Set maximum GPU clock speeds for G5 instances
.\nvidia-smi -ac "6250,1710"

# Verify GPU status
.\nvidia-smi
```

### 5. Install NICE DCV Server
```powershell
# Download and install NICE DCV
$DcvUrl = "https://d1uj6qtbmh3dt5.cloudfront.net/nice-dcv-server-x64-Release.msi"
Invoke-WebRequest -Uri $DcvUrl -OutFile "$env:TEMP\dcv-server.msi"
Start-Process msiexec.exe -ArgumentList "/i $env:TEMP\dcv-server.msi /quiet /norestart" -Wait

# Configure DCV for optimal performance
$DcvConfig = @"
[display]
target-fps=60
[connectivity]
web-port=8443
"@
$DcvConfig | Out-File -FilePath "C:\Program Files\NICE\DCV\Server\conf\dcv.conf" -Encoding ASCII

# Start DCV service
Start-Service dcvserver

# Create DCV session for Administrator
dcv create-session --type=console --owner Administrator console
```

### 6. Configure DCV Client Connection

#### Download DCV Client
1. Download NICE DCV Client from: https://www.amazondcv.com/
2. Install on your local machine (Windows/Mac/Linux)

#### Create Connection File
Create a `.dcv` file with your instance details:
```
[connect]
host=YOUR_INSTANCE_PUBLIC_IP
port=8443
web-port=8443
```

Save as `vmix-server.dcv` and double-click to connect.

#### Alternative: Browser Connection
Open browser: `https://YOUR_INSTANCE_PUBLIC_IP:8443`
- Accept security certificate warning
- Login with Windows Administrator credentials

### 7. Install vMix
1. Download vMix from official website
2. Run installer with default settings
3. Configure GPU acceleration in vMix settings
4. Set output resolution to match your requirements

#### vMix Performance Optimization
Configure these settings in vMix for optimal performance:

**Settings > General:**
- Enable "Use Hardware Acceleration"
- Set "Maximum Memory Usage" to 75% of available RAM
- Enable "Use GPU for Scaling"

**Settings > Performance:**
- Set "Render Quality" to High
- Enable "Multi-threaded Decoding"
- Set "Preview Quality" to Medium (saves resources)

**Settings > Output:**
- Use H.264 hardware encoding (NVENC)
- Set bitrate based on your streaming requirements
- Enable "Low Latency Mode" if needed

Reference: https://www.vmix.com/knowledgebase/article.aspx/32/optimising-performance

### 8. Performance Optimization
```powershell
# Disable Windows visual effects
$RegPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\VisualEffects"
Set-ItemProperty -Path $RegPath -Name "VisualFXSetting" -Value 2

# Set high performance power plan
powercfg /setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c

# Restart to apply all changes
Restart-Computer -Force
```

## Post-Installation

### Connect via NICE DCV
1. Open browser: `https://[instance-public-ip]:8443`
2. Login with Windows credentials
3. Launch vMix and configure your production setup

## Troubleshooting

### Check DCV Service Status
```powershell
# Check if DCV service is running
Get-Service dcvserver

# Check DCV port 8443 is listening
netstat -an | findstr :8443

# Start DCV service if stopped
Start-Service dcvserver

# Create DCV session for Administrator if none exists
dcv create-session --type=console --owner Administrator console

# List active DCV sessions
dcv list-sessions

# Check DCV logs
Get-Content "C:\Program Files\NICE\DCV\Server\log\dcv-server.log" -Tail 20
```

### AWS Credentials Error
If you get "Failed to resolve AWS credentials" error:
1. Stop the instance
2. Go to Actions > Security > Modify IAM role
3. Attach the IAM role with AmazonS3ReadOnlyAccess policy
4. Start the instance
5. Retry the NVIDIA driver installation

### GPU Verification
- Open NVIDIA Control Panel
- Verify GRID driver is active
- Check GPU utilization in Task Manager

## Security Group Ports
- **RDP**: 3389 (TCP)
- **NICE DCV**: 8443 (TCP)
- **vMix streaming**: 1935 (TCP) - if using RTMP

## Notes
- GRID drivers provide optimal performance for video production
- G5.4xlarge includes NVIDIA A10G GPU with 24GB VRAM
- Instance optimized for real-time video processing and streaming
- Consider Elastic IP for consistent remote access
