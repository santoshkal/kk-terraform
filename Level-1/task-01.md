# Create Key Pair Using Terraform


## Task:

The Nautilus DevOps team is strategizing the migration of a portion of their infrastructure to the AWS cloud. Recognizing the scale of this undertaking, they have opted to approach the migration in incremental steps rather than as a single massive transition. To achieve this, they have segmented large tasks into smaller, more manageable units. This granular approach enables the team to execute the migration in gradual phases, ensuring smoother implementation and minimizing disruption to ongoing operations. By breaking down the migration into smaller tasks, the Nautilus DevOps team can systematically progress through each stage, allowing for better control, risk mitigation, and optimization of resources throughout the migration process.

For this task, create a key pair using Terraform with the following requirements:

Name of the key pair should be xfusion-kp.

Key pair type must be rsa.

The private key file should be saved under /home/bob/xfusion-kp.pem.
The Terraform working directory is /home/bob/terraform. Create the main.tf file (do not create a different .tf file) to accomplish this task.

Note: Right-click under the EXPLORER section in VS Code and select Open in Integrated Terminal to launch the terminal.

---

## Solution:

```hcl
resource "tls_private_key" "xfusion-kp" {
  algorithm = "RSA"
  rsa_bits  = 2048
}

resource "aws_key_pair" "xfusion-kp-t1q1" {
  key_name   = "xfusion-kp-t1q1"
  public_key = tls_private_key.xfusion-kp.public_key_openssh
}

resource "local_file" "private_key" {
  content  = tls_private_key.xfusion-kp.private_key_pem
  filename = "/home/bob/xfusion-kp-t1q1.pem"
}
```

Similar, but simpler:

```hcl
resource "tls_private_key" "rsa_key"{
    algorithm = "RSA"
    rsa_bits = 4096
}

resource "aws_key_pair" "aws_key" {
  key_name   = "xfusion-kp"
  public_key = tls_private_key.rsa_key.public_key_openssh
}

resource "local_file" "key_local" {
  content  = tls_private_key.rsa_key.private_key_pem
  filename = "/home/bob/xfusion-kp.pem"
}
```

