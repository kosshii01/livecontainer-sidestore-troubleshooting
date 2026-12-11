# Architecture / 構造と管理情報

Official [combined installation documentation](https://livecontainer.github.io/docs/installation/lc_sidestore) describes a host with built-in SideStore using one free app slot.

```mermaid
flowchart TD
  A[iOS device] --> B[Standalone SideStore app]
  A --> C[LiveContainer + SideStore host]
  C --> D[Built-in SideStore]
  D --> E[My Apps management database]
  E -. record .-> B
  E -. record .-> C
```

My Apps is a signing-management list, not a manifest of components embedded in the host. The standalone app can be removed while its database record remains. This case displayed an old standalone record with original bundle identifier com.SideStore.SideStore and a different build from the embedded SideStore. The surviving host has the built-in signing interface and does not need a separately installed standalone app simply to function.

After standalone removal and obsolete record cleanup:

```mermaid
flowchart TD
  A[iOS device] --> C[LiveContainer + SideStore host]
  C --> D[Built-in SideStore]
  D --> E[My Apps management database]
  E -. host record .-> C
```

日本語：My Appsは署名管理台帳であり、アプリ内部に含まれる機能一覧ではない。紫色の独立したSideStoreの記録を消すことと、統合版の内蔵機能を消すことは異なる。今回、削除後に内蔵側の操作が動いたという報告はこの区別と整合する。管理情報が残った正確な内部実装原因は未特定。
