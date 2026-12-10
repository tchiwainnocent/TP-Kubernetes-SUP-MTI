# On part de l'image python slim qu'on a téléchargée à l'exo 1
FROM python:3.12-slim

# On se place dans un dossier de travail dans le conteneur
WORKDIR /app

# On copie d'abord les dépendances pour optimiser le cache
COPY requirements.txt .

# On installe Flask
RUN pip install --no-cache-dir -r requirements.txt

# On copie notre code Python
COPY app.py .

# On indique que l'application écoute sur le port 5000
EXPOSE 5000

# La commande de démarrage
CMD ["python", "app.py"]