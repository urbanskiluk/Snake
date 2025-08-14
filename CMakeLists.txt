cmake_minimum_required(VERSION 3.15)
project(Snake)

set(CMAKE_CXX_STANDARD 17)

find_package(SFML 2.5 REQUIRED COMPONENTS system window graphics audio)

add_executable(Snake
        main.cpp
        Movement.cpp Movement.h
        Apple.cpp Apple.h
        GameOver.cpp GameOver.h
        Spider.cpp Spider.h
        Food.cpp Food.h
        Banana.cpp Banana.h
        Orange.cpp Orange.h
        Obstacles.cpp Obstacles.h
        LevelParameters.cpp LevelParameters.h
        LevelUpdater.cpp LevelUpdater.h
        Enemy.cpp Enemy.h
)

target_link_libraries(Snake PRIVATE sfml-system sfml-window sfml-graphics sfml-audio)
