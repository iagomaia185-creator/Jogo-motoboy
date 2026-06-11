 aq msmimport pygame
import sys
import random
import math

pygame.init()
pygame.mixer.init()

LARGURA, ALTURA = 800, 600
tela = pygame.display.set_mode((LARGURA, ALTURA))
pygame.display.set_caption("Motoboy Adventure - Com Baú")
relogio = pygame.time.Clock()
fonte = pygame.font.SysFont("Arial", 22)
fonte_grande = pygame.font.SysFont("Arial", 40)

def criar_som_sintetico(tipo):
    sample_rate = 22050
    pygame.mixer.pre_init(sample_rate, -16, 1, 512)
    buffer = bytearray()
    if tipo == "pulo":
        duracao = 0.15
        for i in range(int(sample_rate * duracao)):
            freq = 150 + (i * 4)
            valor = int(32767 * math.sin(2 * math.pi * freq * i / sample_rate))
            buffer.extend(valor.to_bytes(2, byteorder='little', signed=True))
    elif tipo == "acerto":
        duracao = 0.12
        for i in range(int(sample_rate * duracao)):
            freq = random.randint(80, 180)
            valor = int(15000 * math.sin(2 * math.pi * freq * i / sample_rate))
            buffer.extend(valor.to_bytes(2, byteorder='little', signed=True))
    return pygame.mixer.Sound(buffer=bytes(buffer))

som_pulo = criar_som_sintetico("pulo")
som_acerto = criar_som_sintetico("acerto")

estado_jogo = "MENU"
fase_atual = 1
fases_liberadas = [1]

vidas_jogador = 3
pontuacao = 0

moto_x, moto_y = 100, 500
velocidade_x = 7   
velocidade_y = 0
gravidade = 0.8
no_chao = False
empinando = False

lista_fumaca = []       
ataques_cidade = [] 
tempo_ataque_cidade = 0

arvores_rural = [
    pygame.Rect(450, 470, 30, 80),   
    pygame.Rect(900, 470, 30, 80)    
]
porco_rect = pygame.Rect(700, 510, 40, 40)
vaca_rect = pygame.Rect(1200, 490, 60, 60)

camera_x = 0
chao_y = 550
linha_chegada_rect = pygame.Rect(1600, 450, 40, 100)

def resetar_fase():
    global moto_x, moto_y, velocidade_y, camera_x, lista_fumaca, ataques_cidade, tempo_ataque_cidade
    global porco_rect, vaca_rect
    moto_x, moto_y = 100, 400
    velocidade_y = 0
    camera_x = 0
    ataques_cidade = []
    lista_fumaca = []
    tempo_ataque_cidade = 0
    empinando = False
    porco_rect.x = 700
    vaca_rect.x = 1200

while True:
    tela.fill((135, 206, 235)) if fase_atual == 1 else tela.fill((245, 140, 70))
    
    for evento in pygame.event.get():
        if evento.type == pygame.QUIT:
            pygame.quit()
            sys.exit()
            
        if evento.type == pygame.KEYDOWN:
            if estado_jogo == "MENU" and evento.key == pygame.K_RETURN:
                estado_jogo = "SELECAO"
            elif estado_jogo == "SELECAO":
                if evento.key == pygame.K_1 and 1 in fases_liberadas:
                    fase_atual = 1
                    vidas_jogador = 3
                    pontuacao = 0
                    resetar_fase()
                    estado_jogo = "JOGANDO"
                if evento.key == pygame.K_2 and 2 in fases_liberadas:
                    fase_atual = 2
                    vidas_jogador = 3
                    resetar_fase()
                    estado_jogo = "JOGANDO"
            elif (estado_jogo == "VITORIA_TOTAL" or estado_jogo == "GAME_OVER") and evento.key == pygame.K_RETURN:
                estado_jogo = "MENU"

    if estado_jogo == "JOGANDO":
        teclas = pygame.key.get_pressed()
        if teclas[pygame.K_LEFT]: moto_x -= velocidade_x
        if teclas[pygame.K_RIGHT]: moto_x += velocidade_x
        
        if teclas[pygame.K_SPACE] and no_chao:
            som_pulo.play()
            velocidade_y = -15  
            no_chao = False

        if teclas[pygame.K_UP] and no_chao:
            empinando = True
            if random.random() < 0.4:
                lista_fumaca.append([moto_x - 5, moto_y + 40, random.randint(4, 8), 255])
        else:
            empinando = False

        for fumaca in lista_fumaca[:]:
            fumaca[0] -= 1
            fumaca[1] -= 0.5
            fumaca[3] -= 5
            if fumaca[3] <= 0: lista_fumaca.remove(fumaca)

        velocidade_y += gravidade
        moto_y += velocidade_y

        if moto_y >= chao_y - 50:
            moto_y = chao_y - 50
            velocidade_y = 0
            no_chao = True

        rect_moto = pygame.Rect(moto_x, moto_y, 60, 50)

        if fase_atual == 1:
            if rect_moto.colliderect(linha_chegada_rect):
                if 2 not in fases_liberadas: fases_liberadas.append(2)
                pontuacao += 500
                estado_jogo = "SELECAO"
            
            tempo_ataque_cidade += 1
            if tempo_ataque_cidade >= 30:
                nova_chave = pygame.Rect(moto_x + 600, 520, 20, 15)
                ataques_cidade.append(nova_chave)
                tempo_ataque_cidade = 0

            for chave in ataques_cidade[:]:
                chave.x -= 6
                if chave.colliderect(rect_moto):
                    som_acerto.play()
                    vidas_jogador -= 1
                    ataques_cidade.remove(chave)
                    if vidas_jogador <= 0: estado_jogo = "GAME_OVER"
                elif chave.x < camera_x - 50: 
                    ataques_cidade.remove(chave)

        elif fase_atual == 2:
            if rect_moto.colliderect(linha_chegada_rect):
                pontuacao += 1000
                estado_jogo = "VITORIA_TOTAL"

            porco_rect.x -= 4
            vaca_rect.x -= 3

            if porco_rect.x < camera_x - 100: porco_rect.x = moto_x + 700
            if vaca_rect.x < camera_x - 100: vaca_rect.x = moto_x + 900

            for arvore in arvores_rural:
                if rect_moto.colliderect(arvore):
                    som_acerto.play()
                    vidas_jogador -= 1
                    moto_x -= 100
                    if vidas_jogador <= 0: estado_jogo = "GAME_OVER"

            if rect_moto.colliderect(porco_rect):
                som_acerto.play()
                if empinando: 
                    pontuacao += 100
                    porco_rect.x = moto_x + 700
                else:
                    vidas_jogador -= 1
                    moto_x -= 100
                    if vidas_jogador <= 0: estado_jogo = "GAME_OVER"

            if rect_moto.colliderect(vaca_rect):
                som_acerto.play()
                vidas_jogador -= 1
                moto_x -= 100
                if vidas_jogador <= 0: estado_jogo = "GAME_OVER"

        camera_x = moto_x - 300
        if camera_x < 0: camera_x = 0

        for b in range(0, 2500, 50):
            if fase_atual == 1:
                pygame.draw.rect(tela, (60, 60, 65), (b - camera_x, chao_y, 50, 50))
                pygame.draw.rect(tela, (255, 255, 255), (b - camera_x + 15, chao_y + 5, 20, 4))
            else:
                pygame.draw.rect(tela, (120, 75, 45), (b - camera_x, chao_y, 50, 50))
                pygame.draw.rect(tela, (45, 160, 45), (b - camera_x, chao_y, 50, 10))

        txt_placar = fonte.render(f"PONTOS: {pontuacao:05d}", True, (255, 255, 0) if fase_atual == 1 else (255, 255, 255))
        txt_vidas = fonte.render(f"VIDAS: {'❤️ ' * vidas_jogador}", True, (255, 255, 255))
        tela.blit(txt_placar, (20, 20))
        tela.blit(txt_vidas, (20, 50))

        pygame.draw.rect(tela, (255, 255, 255), (linha_chegada_rect.x - camera_x, linha_chegada_rect.y, 40, 100))

        if fase_atual == 1:
            for chave in ataques_cidade:
                pygame.draw.rect(tela, (255, 50, 50), (chave.x - camera_x, chave.y, 20, 15))
            tela.blit(fonte.render("Fase 1: Cidade", True, (0, 0, 0)), (250, 20))
        elif fase_atual == 2:
            tela.blit(fonte.render("Fase 2: Fazenda (Dê GRAU no Porco!)", True, (255, 255, 255)), (250, 20))
            for arvore in arvores_rural:
                pygame.draw.rect(tela, (100, 60, 30), (arvore.x - camera_x, arvore.y + 40, 30, 40))
                pygame.draw.circle(tela, (30, 120, 30), (arvore.x - camera_x + 15, arvore.y + 20), 35)
            pygame.draw.rect(tela, (255, 180, 180), (porco_rect.x - camera_x, porco_rect.y, 40, 40), border_radius=5)
            pygame.draw.rect(tela, (240, 240, 240), (vaca_rect.x - camera_x, vaca_rect.y, 60, 60), border_radius=8)

        for fumaca in lista_fumaca:
            pygame.draw.circle(tela, (160, 160, 160), (int(fumaca[0] - camera_x), int(fumaca[1])), int(fumaca[2]))

        # ==========================================
        # 🛵 DESENHO DA MOTO COM O BAÚ PERSONALIZADO
        # ==========================================
        surface_moto = pygame.Surface((75, 55), pygame.SRCALPHA) # Aumentado para caber o baú
        
        # 1. Desenha o Baú (Atrás da moto)
        # Corpo do Baú: Azul
