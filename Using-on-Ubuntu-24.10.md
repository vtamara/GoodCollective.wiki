export NODE_OPTIONS="--max-old-space-size=4096"

yarn build


cd packages/contracts
mkdir deployments
yarn deploy

```
ost 0x06cd7788D77332cF1156f1E327eBC090B5FF16a3
Duplicate definition of Transfer (Transfer(address,address,uint256,bytes), Transfer(address,address,uint256))
Duplicate definition of Transfer (Transfer(address,address,uint256,bytes), Transfer(address,address,uint256))
deployed gd host: 0x06cd7788D77332cF1156f1E327eBC090B5FF16a3
deploying "SwapRouterMock" (tx: 0xcdf3cbcc48c0e8ab643b5993701506f1aa03ca9294b86b1332f29341ae6d8780)...: deployed at 0xc3e53F4d16Ae77Db1c982e75a937B9f60FE63690 with 227867 gas
deployed test gd and sf host 0xc5a5C42992dECbae36851359345FE25997F5C42d 0x06cd7788D77332cF1156f1E327eBC090B5FF16a3
deployed test gd and sf host 0xc5a5C42992dECbae36851359345FE25997F5C42d 0x06cd7788D77332cF1156f1E327eBC090B5FF16a3 0xc3e53F4d16Ae77Db1c982e75a937B9f60FE63690
deploying "HelperLibrary" (tx: 0xe818bdd787af8e2983edb2c00dcdc0c6751c4e070f1b8e5504993cd4a62d6eec)...: deployed at 0xa82fF9aFd8f496c3d6ac40E2a0F282E47488CFc9 with 1310504 gas
deploying pool impl [
  '0x06cd7788D77332cF1156f1E327eBC090B5FF16a3',
  '0xc3e53F4d16Ae77Db1c982e75a937B9f60FE63690'
]
deploying "DirectPaymentsPool" (tx: 0x0a918f072dfbc3f28133016e4953e848830d705e2f9d299a645972b136138468)...: deployed at 0x1613beB3B2C4f22Ee086B2b38C1476A3cE7f78E8 with 5360097 gas
deploying "ProvableNFT_Implementation" (tx: 0x2a8e35606840202260e4fb61ac40dcbf7205522f5882e71c5b839822fa2f40b4)...: deployed at 0x851356ae760d987E095750cCeb3bC6014560891C with 3012368 gas
deploying "ProvableNFT_Proxy" (tx: 0x5bd0efc78a8762134f6eb09e86a4494a6c7ce1b90d06a3a9ea1de7b3bd8280d4)...: deployed at 0xf5059a5D33d5853360D16C683c16e67980206f36 with 382385 gas
deploying "DirectPaymentsFactory_Implementation" (tx: 0x9a6f81508dd0d04f3f0dd86d294bb5fae094b37d59f3ae43dbbe22f35a03c628)...: deployed at 0x95401dc811bb5740090279Ba06cfA8fcF6113778 with 3509489 gas
deploying "DirectPaymentsFactory_Proxy" (tx: 0xdf1478188b428bc706cd0be2db9352e06114ec94ebdb76b93c247108c23afcc1)...: deployed at 0x998abeb3E57409262aE5b751f60747921B33613E with 655064 gas
granting nft admin rights to factory
deployed test gd and sf host 0xc5a5C42992dECbae36851359345FE25997F5C42d 0x06cd7788D77332cF1156f1E327eBC090B5FF16a3 0xc3e53F4d16Ae77Db1c982e75a937B9f60FE63690
reusing "HelperLibrary" at 0xa82fF9aFd8f496c3d6ac40E2a0F282E47488CFc9
deploying pool impl [
  '0x06cd7788D77332cF1156f1E327eBC090B5FF16a3',
  '0x5615CDAb10dc425a742d643d949a7F474C01abc4'
]
deploying "UBIPool" (tx: 0xed65adab5c04096fd24d276179b6c3d4d855c09963ce4ce9c19750c541e54917)...: deployed at 0x4826533B4897376654Bb4d4AD88B7faFD0C98528 with 4784985 gas
deploying "UBIPoolFactory_Implementation" (tx: 0x0d0f6c1e3deaef068be99ca257dacca249bbf4611cf64cf1f8d01c451bca2daf)...: deployed at 0x99bbA657f2BbC93c02D617f8bA121cB8Fc104Acf with 3360281 gas
deploying "UBIPoolFactory_Proxy" (tx: 0x8bfe44ef0ab6695a91ed44deee4ae3abba914b76260b8cb2ef784581bcd1d7f0)...: deployed at 0x0E801D84Fa97b50751Dbf25036d067dCf18858bF with 631833 gas
```
