# Imagen base con CUDA 13 y herramientas de desarrollo
FROM nvidia/cuda:13.0.1-devel-ubuntu22.04

# Evitar prompts interactivos
ENV DEBIAN_FRONTEND=noninteractive

# Actualizar e instalar dependencias básicas
RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 python3-pip python3-dev git wget curl build-essential \
    && rm -rf /var/lib/apt/lists/*

# Crear un alias para python
RUN update-alternatives --install /usr/bin/python python /usr/bin/python3 1

# Copiar requirements.txt
WORKDIR /workspace
COPY requirements.txt .

# Instalar las librerías Python
RUN pip3 install --upgrade pip setuptools wheel \
    && pip3 install -r requirements.txt

# Crear usuario no-root (opcional, recomendable)
RUN useradd -ms /bin/bash devuser
USER devuser

# Directorio de trabajo
WORKDIR /workspace

# Entrar en bash por defecto
CMD ["/bin/bash"]
