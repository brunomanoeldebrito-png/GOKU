import pygame
import sys

# Inicializar Pygame
pygame.init()

# Configurações da tela
largura = 800
altura = 600
tela = pygame.display.set_mode((largura, altura))
pygame.display.set_caption("GOKU")

# Cores
BRANCO = (255, 255, 255)
VERMELHO = (255, 0, 0)

# Posição do jogador
x = 50
y = 50
velocidade = 5

# Loop principal
while True:
    # Eventos
    for evento in pygame.event.get():
        if evento.type == pygame.QUIT:
            pygame.quit()
            sys.exit()

    # Teclas pressionadas
    teclas = pygame.key.get_pressed()
    if teclas[pygame.K_LEFT]:
        x -= velocidade
    if teclas[pygame.K_RIGHT]:
        x += velocidade
    if teclas[pygame.K_UP]:
        y -= velocidade
    if teclas[pygame.K_DOWN]:
        y += velocidade

    # Atualizar tela
    tela.fill(BRANCO)  # Limpa a tela
    pygame.draw.rect(tela, VERMELHO, (x, y, 50, 50))  # Desenha o jogador
    pygame.display.update()# GOKU
