# SigmaOS-gogcom

SigmaOS integration component for **GOG.com launcher**.

## Commands

```bash
sigmaos-gogcom install   # install package + deploy defaults
sigmaos-gogcom deploy    # copy config templates to $HOME
sigmaos-gogcom status    # binary/package/config report
sigmaos-gogcom reset     # remove deployed config
sigmaos-gogcom open      # launch the application
```

## Design

- Shell-based component manager (Omarchy-style per-app repos)
- Secure defaults; no secrets stored
- Deterministic `test.sh` with isolated `$HOME`
