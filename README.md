# NotiTools Custom Manifests

NotiTools bu depoyu 1. sirada tarar. Yeni oyun eklemek icin:

1. Oyunun Steam App ID'si ile yeni bir branch olustur (orn: 4115450).
2. O branch icine su dosyalari yukle:
   - <AppID>.lua (zorunlu)
   - <DepotID>_<ManifestID>.manifest dosyalarini (varsa)
   - key.vdf (varsa)
3. NotiTools hic guncelleme almadan bu branch'i otomatik gorup indirir.
