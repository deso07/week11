# Неделя 11 — AMM и концентрированная ликвидность (Raydium CLMM)

Свои тестовые токены, свой CLMM-пул Raydium в devnet и позиция с моего кошелька. Программа vault на этой неделе не меняется (код недель 8–10 лежит здесь же).

## Адреса

| | |
|---|---|
| TOKEN_A | [`3RxPercd…`](https://explorer.solana.com/address/3RxPercdS4ZwMmvEzqvy7T8Th24RgsMvJVozxVUojVt4?cluster=devnet) |
| TOKEN_B | [`E2RwYaGt…`](https://explorer.solana.com/address/E2RwYaGt2hen4RyWyiiYB5BcjUZkCU6JV6M1PdbZPNMp?cluster=devnet) |
| **Пул** Raydium CLMM | [`9k5sPxi1…`](https://explorer.solana.com/address/9k5sPxi1QDsNf4U5ztHMikAB2wqPpre6tb9DaFGugvsv?cluster=devnet) |
| Конфиг пула (fee 0.25%, tickSpacing 60) | [`CD4aJtX1…`](https://explorer.solana.com/address/CD4aJtX11cqTCAc83nxSPkkh5JW2yjD6uwHeovjqQ1qu?cluster=devnet) |
| **Позиция** (NFT) | [`E681YZUF…`](https://explorer.solana.com/address/E681YZUFVbrfEYdfAjJUcYqBACzBTdDe3c8DihzBu8By?cluster=devnet) |
| Personal position | [`J3ETVPdc…`](https://explorer.solana.com/address/J3ETVPdcSFKm15qxWXaSn8vG7w1m7M1ksgVekheDyk2B?cluster=devnet) |
| Создание пула | [tx](https://explorer.solana.com/tx/3qb6PmrMHbxGGUqQSfYVejoxr1ZBs1mRTppog3vSDRAyknW3jhStjcgaRBWGzjK5ybxCdFueBAQeFsqqJxQUJmbh?cluster=devnet) |
| Открытие позиции | [tx](https://explorer.solana.com/tx/4L3bDGp27WnPjJnPK3op75FNgBTsrBA67joxQkpgUvA37ddPiKLED5tdS58hd6VfJXBdvZN9bLVCHhT93wKSyNTZ?cluster=devnet) |
| Программа Raydium CLMM (devnet) | [`DRayAUgE…`](https://explorer.solana.com/address/DRayAUgENGQBKVaX8owNhgzkEDyoHTGVEGHVJT1E9pfH?cluster=devnet) |

Все адреса также в `devnet-pool.json` — его используют скрипты недель 12–13.

## Цена и диапазон

- **Текущая цена пула: 1 TOKEN_A = 1 TOKEN_B** (стартовая цена при создании).
- **Диапазон позиции: 0.9 – 1.1** (тики −1080 … 960), то есть ±10% от цены. В позицию положено 100 000 TOKEN_A и столько же TOKEN_B.

**Почему такой диапазон.** Токены учебные, и цена может двигаться только от обменов в нашем пуле, которые мы же и делаем. Поэтому:
- уже, чем «от 0 до бесконечности»: вся ликвидность работает около текущей цены, и комиссии с каждого обмена выше;
- ±10%, а не ±1%: обмены на неделях 12–13 (сотни и тысячи токенов) не выбивают цену из диапазона, и позиция не «засыпает»;
- шире ±10% нет смысла: ликвидность размазалась бы, и даже небольшие обмены сильнее двигали бы цену.

## Как это работает

- **AMM**: пул сам держит два токена, цену задаёт формула, а не стакан заявок. Крупная сделка двигает цену сильнее (price impact).
- **CLMM**: провайдер выбирает ценовой диапазон. Пока цена внутри, его деньги участвуют в обменах и зарабатывают комиссию. Вышла цена за диапазон — позиция целиком в одном токене и ничего не зарабатывает, пока цену не вернут или диапазон не передвинут.
- Позиция в Raydium — это **NFT**: кто держит NFT, тот владеет позицией.
- Цены разбиты на **тики** (шаг 60 у этого пула). Тик *i* ↔ цена 1.0001^i.

## Запуск

```bash
npm install
solana config set --url devnet   # нужно ~0.3 SOL
ANCHOR_WALLET=~/.config/solana/id.json npm run create-pool
```

Скрипт `scripts/create-pool.ts` (Raydium SDK v2): создаёт два токена и выпускает по 1 000 000 себе → берёт из API Raydium конфиг комиссий → создаёт пул с ценой 1 → открывает позицию 0.9–1.1 → сохраняет `devnet-pool.json`.
