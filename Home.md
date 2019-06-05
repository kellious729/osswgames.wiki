# Snake Game
## 1.게임방법
### 
 - 첫 화면에서 검은색의 뱀이 있습니다. 방향키의 상하좌우를 움직이면 뱀이 이동을 합니다. 2인용 게임의 경우에는 (w,s,a,d,)와 (i,j,k,l)가 상하좌우입니다.
 - 벽에 닿으면 뱀이 사망하면서 게임이 끝이 납니다.
 - 서로의 몸이 머리에 닿으면 사망합니다.
 - 먹이를 먹으면 몸의 길이가 길어지고 Score가 증가 또는 감소합니다.
 - 각 먹이마다 특징이 있습니다.
     - 노란색 먹이 = 점수 1점증가 및 속도 1증가 
     - 초록색 먹이 = 점수 2점 증가 및 속도 1증가 
     - 검정색 먹이 = 점수 1점 증가 상대방 -1점 감소 및 속도 2증가 
     - 보라색 먹이 = 상대방 점수 -3점 및 속도 2증가

## 2.수정사항
### 
 - 기존의 먹이 1개에서 각 특징이 있는 먹이를 4개로 변경하였습니다.
 - 2인용이 플레이가 가능하게 되었습니다.
 - 먹이를 먹었을 시 속도변화가 일어나도록 조정하였습니다.
 - 죽었을 시 효과음이 나오도록 설정하였습니다.
 - 먹이를 먹었을 시 먹는 소리가 나도록 설정하였습니다.
 - 배경음악을 한국 노래로 바꿨습니다.
 - 뱀의 머리가 상대편의 몸에 닿으면 죽게 설정하였습니다.

## 3. 참조 URL
### 
- https://github.com/AgarwalGeeks/SnakeGame
 - https://github.com/xtur/SnakesAllAround


## 4.Licence
### Copyright 2017-2019 Grant Jenks

Licensed under the Apache License, Version 2.0 (the "License"); you may not use
this file except in compliance with the License.  You may obtain a copy of the
License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed
under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR
CONDITIONS OF ANY KIND, either express or implied.  See the License for the
specific language governing permissions and limitations under the License.

