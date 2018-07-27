Like *Menagerie* itself, this document is meant for everyone. I won't deny it helps to know a programming language or two if you want to mod a game -- even this one -- but I've done my best throughout to explain things in plain English, to use terms that you don't need a computer science degree to understand, and to maintain consistent language throughout.

## Definitions vs. instances

At various places in the Guidebook, I invoke the metaphor of **blueprints and houses** to describe the relationship between the (capital-E) *Entities* defined by data files and the (lowercase-e) *entities* inside the game. In real life, multiple houses can be built from the same blueprint, which means they'll always share certain properties; they'll probably also have the same name in the builders' catalog. But once the houses are built, they become more than just a blueprint -- in addition to houses, they become *homes*, with non-blueprint properties like family members and furniture.

Our data **definitions** are a lot like blueprints. The game's `pufig.data` file is the blueprint for Pufig, which is a Monster, which is an Entity. The (lowercase-p) pufigs walking around in your garden are **instantiations** of (capital-P) Pufig, according to its definition -- in other words, houses built on the Pufig blueprint. They'll always have certain Pufig traits in common, but it's their not-explicitly-Pufig traits, like their individual personality and preferences, that differentiate them from each other (and from other monsters).

I use the capital/lowercase distinction throughout the Guidebook to differentiate between definitions and instances. 

## Basic Terms

#### Mod

A **mod** is a collection of files that modify the game in some way. Also known as a *content pack*. Mods should always live inside their own folders, which can be placed inside the `res://mods/` or `user://mods/` directories (see the [**Loading Content**](#) section for more info).

Mods are made up of a few different kinds of files. They always include at least one [*data file*](#data-file), usually include some [*resources*](#resource), and can sometimes have [*scripts*](#script) or [*schemas*](#schema).

#### Content pack

A **content pack** is just another name for a *mod*, with one exception: Menagerie's *base data* is obviously not a mod, but it still counts as a content pack. As such, I think "content pack" is technically a more appropriate term, but "mod" is definitely a lot easier to throw around.

#### Data file

The subject of this guide. A **data file** is a file *you* create as part of a mod; it defines an [*Entity*](#entity-entity). Data files should have a filename matching their Entity ID, have extension `.data`, and be located inside a mod folder (see [**Loading Content**](#)).

The contents of a data file can be referred to as a *data definition* or an *Entity definition*, and must be in valid JSON format. Most of this guide deals with writing good data files; the [**Data Syntax**](#) section is a good place to get started.

#### Entity & entity

An **Entity** (capitalized) is anything defined by a *data file*. There are several *types* (also called *categories*) of Entity, including but not limited to Monsters, Items, Objects, NPCs, and Events. An Entity is the [blueprint](#definitions-vs-instances) for an entity.

An **entity** (lowercase) is an *instantiation* of an Entity; the house made from the Entity's blueprint. This capital/lowercase convention applies to Entity subtypes (like Monsters) and individual Entity definitions (like Pufigs) as well.

#### Instance/instantiation

A programming term discussed in the section [Definitions vs. instances](#definitions-vs-instances) below. It's not the most intuitive term, but its usage is highly conventional, so I will be relying on it to some extent.

#### Entity ID

Part of the [*schema*](#schema) for every kind of data file. A unique identifier for the Entity you are defining in the data file.

An **Entity ID** should be a *human-readable string*, like `pufig` or `fluffy_tuft`. If multiple data files are found with the same Entity ID when *Menagerie* loads, it will try to merge their content; see the [**Loading Content**](#) section for more info.

#### Unique ID

A **unique ID**, also known as a (lowercase-e) *entity ID*, is a long, random sequence that uniquely identifies an instanced entity.

Unlike [*Entity IDs*](#entity-id), which are chosen by human authors, **unique IDs** are long, random sequences generated inside the game by an algorithm whenever a new entity is [instantiated](#definitions-vs-instances). A **unique ID** could also be referred to as a (lowercase-e) *entity ID*, though that would be pretty confusing.

#### Schema

A **schema** describes the correct structure for a *data file* -- you can think of it as a set of rules that the data file must follow in order for it to be valid. Each *Entity type* has its own schema -- eg, there is a schema for Monsters, another for Items, and so on -- that all data files for that type of Entity must adhere to. All schemas are described in the [Data Specifications](#) section of the Guidebook.

### Data Syntax

#### Collection

A **collection** is a category of data

#### Array

One of the two types of *collection*. A data type characterized by a list of *elements*. In practice, these elements are generally all the same type, although they don't have to be.

#### Dictionary

Another

#### Argument

#### String

#### Integer

### Game Internals

#### Game object

#### Scene

#### Singleton


