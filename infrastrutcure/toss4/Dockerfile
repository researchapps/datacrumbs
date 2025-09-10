FROM ghcr.io/converged-computing/lc-toss4-base:toss.4.8-2.x86_64

RUN dnf update -y && \
    dnf install -y \
    gcc \
    clang \
    llvm \
    elfutils-libelf-devel \
    kernel-devel \
    kernel-headers \
    make \
    iproute \
    iputils \
    git \
    vim-enhanced \
    which \
    python3-pip \
    cmake \
    llvm-devel \
    intel-oneapi-mpi-devel \
    time \
    yaml-cpp \
    yaml-cpp-devel \
    clang-devel

# RUN dnf update -y && \
#    dnf install -y clang-devel \
#    gcc-toolset-11 \
#    jq

WORKDIR /opt

# Also note we have gcc-toolset-11 there too
RUN . /opt/rh/gcc-toolset-13/enable && \
    git clone --recurse-submodules https://github.com/libbpf/bpftool.git && \
    cd ./bpftool && \
    git checkout tags/v7.5.0 && \
    cd libbpf && \
    git checkout tags/v1.5.0 && \
    cd ./src && \
    make && \
    make install && \
    cd /opt/bpftool/src && \
    make && \
    make install

# should be:
# bpftool v7.5.0
# using libbpf v1.5
# features: llvm, skeletons

# ...                        libbfd: [ OFF ]
# ...               clang-bpf-co-re: [ on  ]
# ...                          llvm: [ on  ]
# ...                        libcap: [ OFF ]

# We still need json-c for cmake files
RUN git clone https://github.com/json-c/json-c.git && \
    cd ./json-c && \
    git checkout tags/json-c-0.15-20200726 && \
    mkdir build && \
    cd build && \
    cmake .. && \
    make -j && \
    make install

RUN git clone -b bugfix/docker https://github.com/LLNL/datacrumbs
COPY ./docker-corona.yaml /opt/datacrumbs/etc/datacrumbs/configs/docker.yaml
RUN . /opt/rh/gcc-toolset-13/enable && \
    . /opt/intel/oneapi/setvars.sh && \
    cd datacrumbs && \
    mkdir build && cd build && \
    cmake -DDATACRUMBS_HOST=docker -DDATACRUMBS_USER=root ../ && \
    make && mkdir -p /logs

ENV PATH=/opt/datacrumbs/build/bin:$PATH
