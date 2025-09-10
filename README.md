# FGS - The Fighting Game Specification

[TOC]



## About

The FGS or FgSpec is a specification and standardization for the creation and documentation of fighting games for both developers and users.



The goal of FGS is to make a standard data and file format structure and workflow for the creating of Fighting games in a game engine agnostic way.

This is done by creating a modular spec that allows creating modules which are useable on their own or can be combined to define structures in a fighting game.



The standardization aspect of FGS allows for modules created for one game, to be used in another game or for easy modding of existing games. This would also make it easier to incrementally build games (e.g. edition one of a game contains certain characters, abilities and moves in a different older game engine, but the FGS allows those things to be easily used in edition two of the game that might use a different game engine or completely different OS / Architecture)



## Features

- Modular building blocks for creating fighting game data

- Allows for extra metadata so your game can implement unique features

- Allows for custom modules and or injecting modules (think of modding)

- Spec defines data in small structures, which can even be used to make games on embedded devices (think old gaming hardware, or maybe arcade machines)

- Spec defines 2 major file storage types for human readable or efficient binary usage

- Existing toolset and C library + Bindings in other languages to work with the spec (WIP)

## Spec

For the full spec and documentation please see [The Documentation]()
