FROM codercom/example-base:ubuntu

USER root

# Install base packages needed for the tools
RUN apt-get update && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        wget \
        unzip \
        gettext \
        jq \
        python3 \
        python3-pip \
        python3-venv \
    && rm -rf /var/lib/apt/lists/*

# Architecture detection helper
RUN ARCH=$(uname -m) && \
    case $ARCH in \
        x86_64) ARCH=amd64 ;; \
        aarch64) ARCH=arm64 ;; \
        *) echo "Unsupported arch: $ARCH" && exit 1 ;; \
    esac && \
    echo $ARCH > /tmp/arch

# mise
RUN ARCH=$(cat /tmp/arch) && \
    curl -fsSL https://mise.run | sh

RUN ARCH=$(cat /tmp/arch) && \
    mv /root/.local/bin/mise /usr/local/bin

# kubectl (stable)
RUN ARCH=$(cat /tmp/arch) && \
    curl -fsSL "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/${ARCH}/kubectl" \
        -o /usr/local/bin/kubectl && \
    chmod +x /usr/local/bin/kubectl

# Helm
RUN ARCH=$(cat /tmp/arch) && \
    curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Kustomize
RUN ARCH=$(cat /tmp/arch) && \
    curl -fsSL "https://raw.githubusercontent.com/kubernetes-sigs/kustomize/master/hack/install_kustomize.sh" | bash && \
    mv kustomize /usr/local/bin/

# eksctl
RUN ARCH=$(cat /tmp/arch) && \
    curl -fsSL "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$(uname -s)_${ARCH}.tar.gz" | \
        tar -xz -C /usr/local/bin && \
    chmod +x /usr/local/bin/eksctl

# yq
RUN ARCH=$(cat /tmp/arch) && \
    YQ_VERSION=$(curl -s https://api.github.com/repos/mikefarah/yq/releases/latest | jq -r .tag_name) && \
    curl -fsSL "https://github.com/mikefarah/yq/releases/download/${YQ_VERSION}/yq_linux_${ARCH}" \
        -o /usr/local/bin/yq && \
    chmod +x /usr/local/bin/yq

# AWS CLI v2
RUN ARCH=$(cat /tmp/arch) && \
    curl -fsSL "https://awscli.amazonaws.com/awscli-exe-linux-$( [ "$ARCH" = "amd64" ] && echo "x86_64" || echo "aarch64" ).zip" \
        -o /tmp/awscliv2.zip && \
    unzip /tmp/awscliv2.zip -d /tmp && \
    /tmp/aws/install && \
    rm -rf /tmp/aws /tmp/awscliv2.zip

# aws-iam-authenticator
RUN ARCH=$(cat /tmp/arch) && \
    VERSION=$(curl -s https://api.github.com/repos/kubernetes-sigs/aws-iam-authenticator/releases/latest | jq -r .tag_name | sed 's/^v//') && \
    curl -fsSL "https://github.com/kubernetes-sigs/aws-iam-authenticator/releases/download/v${VERSION}/aws-iam-authenticator_${VERSION}_linux_${ARCH}" \
        -o /usr/local/bin/aws-iam-authenticator && \
    chmod +x /usr/local/bin/aws-iam-authenticator

# kubeseal
RUN ARCH=$(cat /tmp/arch) && \
    VERSION=$(curl -s https://api.github.com/repos/bitnami/sealed-secrets/releases/latest | jq -r .tag_name | sed 's/^v//') && \
    curl -fsSL "https://github.com/bitnami/sealed-secrets/releases/download/v${VERSION}/kubeseal-${VERSION}-linux-${ARCH}.tar.gz" | \
        tar -xz -C /usr/local/bin && \
    chmod +x /usr/local/bin/kubeseal

# vals
RUN ARCH=$(cat /tmp/arch) && \
    VERSION=$(curl -s https://api.github.com/repos/helmfile/vals/releases/latest | jq -r .tag_name | sed 's/^v//') && \
    curl -fsSL "https://github.com/helmfile/vals/releases/download/v${VERSION}/vals_${VERSION}_linux_${ARCH}.tar.gz" | \
        tar -xz -C /usr/local/bin && \
    chmod +x /usr/local/bin/vals

# kubeconform
RUN ARCH=$(cat /tmp/arch) && \
    VERSION=$(curl -s https://api.github.com/repos/yannh/kubeconform/releases/latest | jq -r .tag_name | sed 's/^v//') && \
    curl -fsSL "https://github.com/yannh/kubeconform/releases/download/v${VERSION}/kubeconform-linux-${ARCH}.tar.gz" | \
        tar -xz -C /usr/local/bin && \
    chmod +x /usr/local/bin/kubeconform

# Clean up
RUN rm -f /tmp/arch && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* /tmp/*

# Switch back to the coder user (already set up in the base image)
USER coder
WORKDIR /home/coder
RUN echo 'eval "$(mise activate bash)"' >> ~/.bashrc


# Ensure tools are on PATH (they are in /usr/local/bin which is already included)
ENV PATH="/usr/local/bin:${PATH}"

CMD ["/bin/bash"]
