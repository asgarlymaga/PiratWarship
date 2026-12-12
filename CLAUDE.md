# PiratWarship

## İş rejimi
- Mən öyrənirəm. Gameplay kodunu (Ship, Cannon, AI, Network, Stats) MƏN yazıram.
- Sənin rolun: izah etmək, plan vermək, kodumu review etmək, səhvləri göstərmək. Mən açıq şəkildə istəməsəm hazır gameplay kodu yazma.
- Editor rutin işlərini (import ayarları, prefab, scene, ProjectSettings) Unity plugin-i ilə sən edə bilərsən, amma əvvəl nə edəcəyini de.
- İzahları Azərbaycan dilində ver, texniki terminləri ingiliscə saxla.
- Hər story kiçik olsun. Böyük işi addımlara böl və kimin nə edəcəyini yaz (mən / sən).

## Spesifikasiya
- Docs/GDD.md: oyunun tam spesifikasiyası. Rəqəmlər və düsturlar oradan.
- Docs/ship_data.json: statlar və yuva koordinatları. Docs/ASSETS.md: asset quruluşu.

## Arxitektura
- Data: ScriptableObject (HullDefinition, GunDefinition, ModuleDefinition).
- Stat hesablamaları: təmiz C# class (ShipStats). MonoBehaviour yoxdur, server də işlədəcək.
- Fizika: FixedUpdate. Burun +X (transform.right). 1 oyun vahidi = 4 px, PPU = 4.

## Qovluqlar
Assets/Scripts/{Data,Ships,Combat,AI,UI,Net}, Assets/Art, Assets/Prefabs, Assets/Scenes, Assets/Tests
