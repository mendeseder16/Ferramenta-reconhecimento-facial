# Ferramenta-reconhecimento-facial

AWS é o Amazon Rekognition (para rostos e objetos) e o Amazon Textract (para documentos). 

Aqui estão os exemplos de código em Python (Boto3) para realizar cada uma dessas tarefas:

1. Reconhecimento Facial e Atributos
Este código identifica rostos em uma imagem e diz se a pessoa está sorrindo, a idade estimada e se está com os olhos abertos. 
python
import boto3

rekognition = boto3.client('rekognition')

def analisar_rostos(foto):
    with open(foto, 'rb') as image:
        response = rekognition.detect_faces(
            Image={'Bytes': image.read()},
            Attributes=['ALL']
        )

    for face in response['FaceDetails']:
        print(f"Idade: {face['Low']} - {face['High']} anos")
        print(f"Sorrindo: {face['Smile']['Value']}")
        print(f"Emoção predominante: {face['Emotions'][0]['Type']}")

analisar_rostos('perfil.jpg')

2. Identificação de Dados em Documentos (Textract)
Ideal para ler RGs, CNHs ou faturas de farmácia, extraindo o texto de forma estruturada.
python
textract = boto3.client('textract')

def extrair_texto(documento):
    with open(documento, 'rb') as doc:
        response = textract.detect_document_text(
            Document={'Bytes': doc.read()}
        )

    for item in response['Blocks']:
        if item['BlockType'] == 'LINE':
            print(f"Texto detectado: {item['Text']}")

extrair_texto('receita_medica.png')


3. Reconhecimento de Elementos (Objetos e Cenas)
Detecta o que há na imagem (ex: "Remédio", "Prateleira", "Carro"). 
python
def detectar_objetos(foto):
    with open(foto, 'rb') as image:
        response = rekognition.detect_labels(
            Image={'Bytes': image.read()},
            MaxLabels=5
        )

    print("Elementos encontrados:")
    for label in response['Labels']:
        print(f"- {label['Name']} (Confiança: {label['Confidence']:.2f}%)")

detectar_objetos('farmacia_interna.jpg')


Dicas para o LAB:
S3: No mundo real, você faria o upload das imagens para um bucket S3 antes de processá-las.

IAM: Certifique-se de que seu usuário tem as permissões AmazonRekognitionFullAccess e AmazonTextractFullAccess.

Casos de Uso: Você pode usar isso na sua farmácia virtual para validar a foto de uma receita médica antes de liberar a venda de um remédio controlado
