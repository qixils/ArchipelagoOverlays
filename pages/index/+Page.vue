<script setup lang="ts">
import { useUrlSearchParams, whenever } from '@vueuse/core';
import { Client } from 'archipelago.js';
import { onMounted, ref } from 'vue';
import TealRailPass from '../../assets/Manual_Splatoon2OctoExpansion_Jackk/Teal Rail Pass.png'
import PurpleRailPass from '../../assets/Manual_Splatoon2OctoExpansion_Jackk/Purple Rail Pass.png'
import LightGreenRailPass from '../../assets/Manual_Splatoon2OctoExpansion_Jackk/Light Green Rail Pass.png'
import MagentaRailPass from '../../assets/Manual_Splatoon2OctoExpansion_Jackk/Magenta Rail Pass.png'
import BlackRailPass from '../../assets/Manual_Splatoon2OctoExpansion_Jackk/Black Rail Pass.png'
import BlueGreenRailPass from '../../assets/Manual_Splatoon2OctoExpansion_Jackk/Blue Green Rail Pass.png'
import PinkRailPass from '../../assets/Manual_Splatoon2OctoExpansion_Jackk/Pink Rail Pass.png'
import SilverRailPass from '../../assets/Manual_Splatoon2OctoExpansion_Jackk/Silver Rail Pass.png'
import BlueRailPass from '../../assets/Manual_Splatoon2OctoExpansion_Jackk/Blue Rail Pass.png'

  const knownItems: Record<string, { name: string, img?: string }[]> = {
    Manual_Splatoon2OctoExpansion_Jackk: [
      // thang
      { name: 'Foundational Thang', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/5/59/OE_Foundation_Thang_icon.png' },
      { name: 'Surrounding Thang', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/b/b7/OE_Surrounding_Thang_icon.png' },
      { name: 'Sealing Thang', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/e/e5/OE_Sealing_Thang_icon.png' },
      { name: 'Precision Thang', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/c/cb/OE_Precision_Thang_icon.png' },
      // objective
      { name: '8 Ball', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/8/8b/OE_8-Ball_Model.png' },
      { name: 'Tower', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/b/bc/S3_icon_Tower_Control.png' },
      { name: 'Rainmaker', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/1/12/S3_icon_Rainmaker.png' },
      { name: 'Orb', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/9/97/OE_Icon_Orb.png' },
      // rail pass
      { name: 'Teal Rail Pass', img: TealRailPass },
      { name: 'Purple Rail Pass', img: PurpleRailPass },
      { name: 'Light Green Rail Pass', img: LightGreenRailPass },
      { name: 'Magenta Rail Pass', img: MagentaRailPass },
      { name: 'Black Rail Pass', img: BlackRailPass },
      { name: 'Blue Green Rail Pass', img: BlueGreenRailPass },
      { name: 'Pink Rail Pass', img: PinkRailPass },
      { name: 'Silver Rail Pass', img: SilverRailPass },
      { name: 'Blue Rail Pass', img: BlueRailPass },
      // weapons
      { name: 'Jet Squelcher', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/9/90/S3_Weapon_Main_Jet_Squelcher_2D_Current.png' },
      { name: 'Aerospray', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/2/22/S3_Weapon_Main_Aerospray_MG_2D_Current.png' },
      { name: 'Sploosh-O-Matic', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/d/da/S3_Weapon_Main_Sploosh-o-matic_2D_Current.png' },
      { name: 'Splattershot Jr.', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/8/81/S3_Weapon_Main_Splattershot_Jr._2D_Current.png' },
      { name: 'L-3 Nozzlenose', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/1/10/S3_Weapon_Main_L-3_Nozzlenose_2D_Current.png' },
      { name: 'Splattershot Pro', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/1/1c/S3_Weapon_Main_Splattershot_Pro_2D_Current.png' },
      { name: '.52 Gal', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/4/4d/S3_Weapon_Main_.52_Gal_2D_Current.png' },
      { name: 'Squeezer', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/e/e5/S3_Weapon_Main_Squeezer_2D_Current.png' },
      { name: 'H-3 Nozzlenose', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/9/91/S3_Weapon_Main_H-3_Nozzlenose_2D_Current.png' },
      { name: 'N-Zap', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/1/1d/S3_Weapon_Main_N-ZAP_%2785_2D_Current.png' },
      { name: '.96 Gal', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/6/66/S3_Weapon_Main_.96_Gal_2D_Current.png' },
      { name: 'Splash-O-Matic', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/4/4c/S3_Weapon_Main_Splash-o-matic_2D_Current.png' },
      { name: 'Splat Roller', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/7/70/S3_Weapon_Main_Splat_Roller_2D_Current.png' },
      { name: 'Dynamo Roller', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/9/98/S3_Weapon_Main_Dynamo_Roller_2D_Current.png' },
      { name: 'Carbon Roller', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/6/65/S3_Weapon_Main_Carbon_Roller_2D_Current.png' },
      { name: 'Flingza Roller', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/b/bc/S3_Weapon_Main_Flingza_Roller_2D_Current.png' },
      { name: 'Splat Charger', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/d/d5/S3_Weapon_Main_Splat_Charger_2D_Current.png' },
      { name: 'Splatterscope', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/9/93/S3_Weapon_Main_Splatterscope_2D_Current.png' },
      { name: 'E-Liter 4K', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/5/51/S3_Weapon_Main_E-liter_4K_2D_Current.png' },
      { name: 'E-Liter 4K Scope', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/8/88/S3_Weapon_Main_E-liter_4K_Scope_2D_Current.png' },
      { name: 'Bamboozler', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/8/83/S3_Weapon_Main_Bamboozler_14_Mk_I_2D_Current.png' },
      { name: 'Goo Tuber', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/5/5a/S3_Weapon_Main_Goo_Tuber_2D_Current.png' },
      { name: 'Squiffer', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/d/d3/S3_Weapon_Main_Classic_Squiffer_2D_Current.png' },
      { name: 'Blaster', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/5/5e/S3_Weapon_Main_Blaster_2D_Current.png' },
      { name: 'Range Blaster', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/0/00/S3_Weapon_Main_Range_Blaster_2D_Current.png' },
      { name: 'Rapid Blaster', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/1/15/S3_Weapon_Main_Rapid_Blaster_2D_Current.png' },
      { name: 'Rapid Blaster Pro', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/6/6c/S3_Weapon_Main_Rapid_Blaster_Pro_2D_Current.png' },
      { name: 'Luna Blaster', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/3/37/S3_Weapon_Main_Luna_Blaster_2D_Current.png' },
      { name: 'Clash Blaster', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/6/62/S3_Weapon_Main_Clash_Blaster_2D_Current.png' },
      { name: 'Inkbrush', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/d/d4/S3_Weapon_Main_Inkbrush_2D_Current.png' },
      { name: 'Octobrush', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/0/04/S3_Weapon_Main_Octobrush_2D_Current.png' },
      { name: 'Slosher', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/9/9a/S3_Weapon_Main_Slosher_2D_Current.png' },
      { name: 'Tri-Slosher', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/4/49/S3_Weapon_Main_Tri-Slosher_2D_Current.png' },
      { name: 'Sloshing Machine', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/0/0f/S3_Weapon_Main_Sloshing_Machine_2D_Current.png' },
      { name: 'Heavy Splatling', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/e/e3/S3_Weapon_Main_Heavy_Splatling_2D_Current.png' },
      { name: 'Hydra Splatling', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/3/3d/S3_Weapon_Main_Hydra_Splatling_2D_Current.png' },
      { name: 'Mini Splatling', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/9/94/S3_Weapon_Main_Mini_Splatling_2D_Current.png' },
      { name: 'Dualie Squelchers', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/4/49/S3_Weapon_Main_Dualie_Squelchers_2D_Current.png' },
      { name: 'Splat Dualies', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/5/5c/S3_Weapon_Main_Splat_Dualies_2D_Current.png' },
      { name: 'Dark Tetra Dualies', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/5/51/S3_Weapon_Main_Dark_Tetra_Dualies_2D_Current.png' },
      { name: 'Dapple Dualies', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/c/c5/S3_Weapon_Main_Dapple_Dualies_2D_Current.png' },
      { name: 'Splat Brella', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/b/b4/S3_Weapon_Main_Splat_Brella_2D_Current.png' },
      { name: 'Tenta Brella', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/3/39/S3_Weapon_Main_Tenta_Brella_2D_Current.png' },
      { name: 'Undercover Brella', img: 'https://cdn.wikimg.net/en/splatoonwiki/images/e/e0/S3_Weapon_Main_Undercover_Brella_2D_Current.png' },
    ]
  }

  const hasWindow = ref(false)
  const hasEditedLogin = ref(false)
  const searchParams = useUrlSearchParams('history')

  const unpackParam = (value: string | string[] | null | undefined) => {
    if (value && Array.isArray(value)) return value[0]
    return value
  }

  const client = ref<Client>()
  const game = ref<string>()
  const items = ref<string[]>([]) // todo: quantity

  const initClient = async () => {
    if (client.value) return // can't disconnect the socket. lol. lmao. lmfao even.

    if (!hasWindow.value) return

    const url = unpackParam(searchParams.url)
    if (!url) return
    if (!url.startsWith('ws')) return

    const slot = unpackParam(searchParams.slot)
    if (!slot) return

    const newClient = new Client()

    newClient.items.on('itemsReceived', (newItems, startingIndex) => {
      items.value = [...new Set([...items.value, ...newItems.map(item => item.name)])]
    })

    newClient.messages.on('connected', async () => {
      // timeout just in case idk lol
      await new Promise((resolve) => setTimeout(resolve, 1000))
      game.value = newClient.game
    })

    await newClient.login(url, slot)

    client.value = newClient
  }

  const reset = () => {
    if (!hasWindow.value) return
    window.location.search = ''
  }

  onMounted(async () => {
    hasWindow.value = true
    await initClient()
  })
</script>

<template>
  <div v-if="game && knownItems[game]" class="game" :class="game">
    <component
      v-for="item in knownItems[game]"
      :is="item.img ? 'img' : 'div'"
      v-bind="{
        ...(item.img && { src: item.img, title: item.name }),
        ...(items.includes(item.name) && { 'archi-obtained': '' }),
      }"
    />
  </div>
  <div v-else class="form">
    <p>server url</p>
    <input v-model="searchParams.url" :type="hasEditedLogin ? 'text' : 'password'" @input="hasEditedLogin = true" :disabled="!!client" />
    <p>slot name</p>
    <input v-model="searchParams.slot" :type="hasEditedLogin ? 'text' : 'password'" @input="hasEditedLogin = true" :disabled="!!client" />
    <button v-if="client" @click="reset()">reset</button>
    <button v-else @click="initClient()">connect</button>
  </div>
</template>

<style>
  .game {
    --gap: 0.5rem;
    --size: 2rem;
    gap: var(--gap);
    padding: var(--gap);
    display: grid;
    grid-auto-rows: var(--size);
    align-items: stretch;
    grid-template-columns: repeat(var(--columns), var(--size));
  }
  .game img {
    width: 100%;
    height: 100%;
    object-fit: contain;
  }
  .game img:not([archi-obtained]) {
    filter: brightness(75%) saturate(75%);
    opacity: 50%;
  }
  .Manual_Splatoon2OctoExpansion_Jackk {
    --columns: 4;
  }
</style>
