# Sérialisation des réponses (cacher le mot de passe)

## Méthode 1 : @Exclude + ClassSerializerInterceptor (approche Nest)
Tag : `exclude-nest-way` (commit f3c4dba)

- Dans l'entité : `@Exclude()` sur `password` (package `class-transformer`)
- Dans le controller : `@UseInterceptors(ClassSerializerInterceptor)` sur la route
- L'intercepteur transforme l'instance `User` en objet simple, en retirant les champs marqués `@Exclude`

Limites :
- La règle est fixée dans l'entité : la même pour toutes les routes
  (impossible, par exemple, de montrer plus de champs à un admin)
- Il faut penser à ajouter l'intercepteur sur chaque route

Revoir le code : `git show exclude-nest-way:src/users/user.entity.ts`

## Méthode 2 : intercepteur personnalisé + DTO de sortie
Branche : `feature/custom-serialize-interceptor`

- ... 