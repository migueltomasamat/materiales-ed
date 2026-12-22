---
hide:
  - navigation
---

# Manual de Git y GitHub profesional

## Configuración inicial y SSH

```bash
git config --global user.name "Nombre Apellidos"
git config --global user.email "correo@iespacomolla.es"
git config --global init.defaultBranch main
ssh-keygen -t ed25519 -C "correo@iespacomolla.es"
```

## Flujo diario con ramas (*Feature Branch Workflow*)

```bash
git switch -c feat/validacion-pedidos
git status
git add src/
git commit -m "feat(pedidos): validar importes negativos con pruebas JUnit"
git push -u origin feat/validacion-pedidos
```

## Resolución segura de conflictos y etiquetas

- Actualiza siempre `main` antes de fusionar (`git fetch origin && git merge origin/main`).
- Usa `.gitignore` para excluir `target/`, `build/`, `.idea/`, `.vscode/` (salvo configuración compartida) y archivos `.class`.
- Etiqueta hitos evaluables con SemVer: `git tag -a v1.0.0 -m "Entrega estable"`.

---

[:lucide-arrow-left: Volver a manuales adicionales](index.md)
