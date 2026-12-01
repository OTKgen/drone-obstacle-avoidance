# Drone Obstacle Avoidance — A* 3D + desvio de objetos lançados (ROS 2 / RViz / Isaac Sim)

![tests](https://github.com/OTKgen/drone-obstacle-avoidance/actions/workflows/tests.yml/badge.svg)
![python](https://img.shields.io/badge/python-3.10%20|%203.12-blue)
![license](https://img.shields.io/badge/license-MIT-green)

Drone simulado que **voa do ponto A ao ponto B desviando de obstáculos**, e que **detecta objetos lançados
contra ele, desvia e volta ao ponto onde estava antes do desvio**. O núcleo é Python puro (testável sem GPU
e sem ROS); a mesma lógica roda como nós **ROS 2** (RViz) e em uma cena do **NVIDIA Isaac Sim**.

> Este é o repositório da **versão 1** (um drone). A evolução (mapa brutalista + enxame de drones) está em
> [drone-swarm-brutalist](https://github.com/OTKgen/drone-swarm-brutalist).

## O que ele faz

- **Planejamento:** A\* em grade 3D (26 vizinhos, 0,5 m), suavização de rota e seguidor de waypoints.
- **Dinâmica:** massa pontual com limites de velocidade (3 m/s) e aceleração (4 m/s²).
- **Desvio de objetos lançados (`dodge.py`):** estima a velocidade de cada bola, prevê o arco por 2 s, simula o
  drone com a mesma dinâmica e, se houver colisão prevista, escolhe entre ~80 velocidades candidatas a mais segura.
  Máquina de estados `CRUISE → DODGE → RETURN → CRUISE`: guarda a posição de antes do desvio e volta a ela.
- **Lançador de bolas** com liga/desliga em tempo de execução e ritmo controlado (uma bola por vez, só depois de
  o drone voltar + 1 s de descanso).
- **ROS 2:** nós `planner_node`, `drone_sim_node`, `obstacle_launcher_node`, câmera simulada, marcadores para o RViz.
- **Isaac Sim:** `isaac_drone.py` monta a cena USD e anima o voo. Também gera animação USD **sem GPU** (veja `docs/isaac_sim.md`).

## Arquitetura

```
 /goal_pose ─►┌──────────────┐  /drone/cmd_vel   ┌────────────────┐
 (RViz)       │ planner_node │ ────────────────► │ drone_sim_node │
              │ A* + Dodge   │ ◄──────────────── │ (massa pontual)│
              └──────┬───────┘  /drone/odom + TF └────────────────┘
   /drone/dynamic_obstacle_markers ▲                    │
              obstacle_launcher_node                    ▼ RViz
```
Os nós conversam por tópicos padrão; trocar o simulador (Gazebo, Isaac Sim) não muda o planejador.

## Como rodar

**Testes (sem ROS, sem GPU):**
```bash
pip install usd-core
python test_all.py && python test_dodge.py && python test_dodge_stub.py && python test_isaac_dodge.py
python dodge_sim.py --trials 30        # missões completas com bolas
```
**ROS 2 + RViz** (Ubuntu 22.04 Humble ou 24.04 Jazzy):
```bash
bash sync_core.sh
cd ros2_ws && colcon build --symlink-install && source install/setup.bash
ros2 launch drone_nav rviz_demo.launch.py
```
Mais detalhes em [`docs/ros2.md`](docs/ros2.md) e [`docs/isaac_sim.md`](docs/isaac_sim.md).

## Resultados medidos (simulação em Python puro / mini-ROS)

| Cenário | Sem desvio | Com `dodge.py` |
|---|---|---|
| 30 missões, 378 bolas (6–9 m/s, arco) | 24 acertos em 159 bolas | **0 acertos** |
| Bolas a 12–16 m/s (limite) | — | 41 acertos em 475 bolas |

O desvio tem limite físico: acima de ~12 m/s o drone (3 m/s, 4 m/s²) não tem tempo de sair.

## O que NÃO foi validado

- Isaac Sim real (GPU, renderização, API 6.2): o script só foi testado com módulos falsos.
- Gazebo: não implementado.
- A "detecção" das bolas vem do lançador (posição + 2 cm de ruído); não há percepção por câmera.

## Estrutura

```
planner3d.py  drone_dynamics.py  dodge.py  threats.py  scene_config.py   # núcleo (Python puro)
mission.py  mission_dodge.py  dodge_sim.py                              # missões sem ROS
scene_builder.py  isaac_drone.py                                        # Isaac Sim / USD
ros2_ws/src/drone_nav/                                                  # pacote ROS 2
test_*.py                                                               # testes (rodam no CI)
docs/                                                                   # guias ROS 2 e Isaac Sim
```
`sync_core.sh` copia o núcleo para dentro do pacote ROS (fonte única na raiz).

## Licença e créditos

MIT (veja `LICENSE`). Desenvolvido com assistência de IA (Claude, Gemini e Codex) para escrever e revisar código;
testes e validação na VM feitos pelo autor.
