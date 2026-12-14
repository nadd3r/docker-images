FROM codercom/example-base:ubuntu

USER root

RUN apt-get update && apt-get install -y fish \
    && echo "$(command -v fish)" >> /etc/shells \
    && rm -rf /var/lib/apt/lists/*

RUN chown -R coder:coder /home/coder

USER coder
WORKDIR /home/coder

RUN curl -fsSL https://mise.run | sh

ENV PATH="/home/coder/.local/bin:${PATH}"

RUN mkdir -p /home/coder/.config/fish \
    && echo 'set -gx PATH /home/coder/.local/bin $PATH' >> /home/coder/.config/fish/config.fish \
    && echo '/home/coder/.local/bin/mise activate fish | source' >> /home/coder/.config/fish/config.fish

RUN printf '%s\n' \
      'export PATH="/home/coder/.local/bin:$PATH"' \
      'eval "$(/home/coder/.local/bin/mise activate bash)"' \
      > /home/coder/.bashrc

RUN printf '%s\n' \
      'export PATH="/home/coder/.local/bin:$PATH"' \
      > /home/coder/.bash_profile \
    && printf '%s\n' \
      'export PATH="/home/coder/.local/bin:$PATH"' \
      > /home/coder/.profile

USER root
RUN chsh -s "$(command -v fish)" coder
USER coder

WORKDIR /home/coder
