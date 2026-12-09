---
title: Offline Looping Workout Video Player
description: Build an offline-first looping exercise video player in Ignite using expo-video, expo-file-system local caching, an interactive SVG muscle picker, and keyless catalog metadata
tags:
  - Expo
  - Video
  - Offline
  - TypeScript
  - Fitness
last_update:
  author: Hristo Bogoev
publish_date: 2026-12-08
---

# Offline Looping Workout Video Player

## Overview

Fitness and coaching apps built with Ignite often need short, muted, looping exercise demos that replay smoothly between sets, even when a gym has weak cellular reception. Streaming the same 3-to-8-second H.264 clip on every set wastes mobile bandwidth and introduces visible buffering stalls.

In this recipe, you will build an offline-first looping workout video screen in an Ignite Expo project using:

- **`expo-video`** (`useVideoPlayer`, `VideoView`) for muted, seamless looping playback
- **`expo-file-system`** (`Paths.cache`, `Directory`, `File.downloadFileAsync`) to cache MP4 clips to device storage after the first view and prefetch upcoming exercises
- **`@movekit-dev/muscle-map`** (`react-native-svg`) for an interactive anatomical muscle picker aligned with 16 canonical muscle groups
- **`movekit`** keyless public catalog metadata (CC BY 4.0, hundreds of exercises from the live catalog at `movekit.com/catalog.json`, no API key required for development and evaluation)

:::note
Public preview MP4 URLs from `https://movekit.com/catalog.json` are watermarked looping evaluation clips intended for development and staging. In production, point `getOrCacheExerciseVideo` at your own licensed media bucket or CDN.
:::

## Appetizer

Start from an existing Ignite app or create a new one:

```sh
npx ignite-cli@latest new WorkoutApp --yes
cd WorkoutApp
```

Install the native Expo modules and packages used in this recipe:

```sh
npx expo install expo-video expo-file-system react-native-svg
npm install movekit @movekit-dev/muscle-map
```

Rebuild your development client if you are running a custom dev build (`npx expo run:ios` or `npx expo run:android`) so the `expo-video`, `expo-file-system`, and `react-native-svg` native modules are linked.

## Steps

### 1. Create a Local MP4 Cache Service

Add `app/services/videoCache.ts` to store downloaded looping MP4 clips inside `Paths.cache/workout-videos`. On repeat plays, the helper resolves the local `file://` URI synchronously without touching the network. On Web, it falls back cleanly to streaming the remote URL.

```ts
// app/services/videoCache.ts
import { Platform } from "react-native"
import { Directory, File, Paths } from "expo-file-system"

const VIDEO_CACHE_DIR = "workout-videos"

export type CachedClip = {
  uri: string
  fromCache: boolean
  bytes: number | null
}

function getCacheDirectory(): Directory {
  const dir = new Directory(Paths.cache, VIDEO_CACHE_DIR)
  if (!dir.exists) {
    dir.create({ intermediates: true, idempotent: true })
  }
  return dir
}

function safeFileName(slug: string): string {
  return `${slug.replace(/[^a-zA-Z0-9_-]/g, "_")}.mp4`
}

export async function getOrCacheExerciseVideo(
  slug: string,
  remoteUrl: string,
): Promise<CachedClip> {
  if (Platform.OS === "web") {
    return { uri: remoteUrl, fromCache: false, bytes: null }
  }

  const target = new File(getCacheDirectory(), safeFileName(slug))
  if (target.exists && target.size > 0) {
    return { uri: target.uri, fromCache: true, bytes: target.size }
  }

  const downloaded = await File.downloadFileAsync(remoteUrl, target, {
    idempotent: true,
  })
  return { uri: downloaded.uri, fromCache: false, bytes: downloaded.size }
}

export async function prefetchExerciseVideos(
  clips: Array<{ slug: string; preview: string }>,
): Promise<void> {
  if (Platform.OS === "web") return
  await Promise.allSettled(
    clips.map((clip) => getOrCacheExerciseVideo(clip.slug, clip.preview)),
  )
}

export function clearWorkoutVideoCache(): number {
  if (Platform.OS === "web") return 0
  const dir = new Directory(Paths.cache, VIDEO_CACHE_DIR)
  if (!dir.exists) return 0
  let count = 0
  for (const item of dir.list()) {
    if (item.exists) {
      item.delete()
      count += 1
    }
  }
  return count
}
```

### 2. Build a Reusable Looping Video Card

Create `app/components/LoopingExerciseCard.tsx`. Keeping a single `useVideoPlayer` instance and calling `player.replaceAsync(videoUri)` when the selected exercise changes avoids native player teardown overhead and keeps switching snappy.

```tsx
// app/components/LoopingExerciseCard.tsx
import { useEffect } from "react"
import { StyleSheet, Text, View } from "react-native"
import { VideoView, useVideoPlayer } from "expo-video"
import type { CatalogExercise } from "movekit"

export interface LoopingExerciseCardProps {
  exercise: CatalogExercise
  videoUri: string
  fromCache: boolean
}

export function LoopingExerciseCard({
  exercise,
  videoUri,
  fromCache,
}: LoopingExerciseCardProps) {
  const player = useVideoPlayer(videoUri, (instance) => {
    instance.loop = true
    instance.muted = true
    instance.play()
  })

  useEffect(() => {
    let active = true
    player
      .replaceAsync(videoUri)
      .then(() => {
        if (active) {
          player.loop = true
          player.muted = true
          player.play()
        }
      })
      .catch(() => {})
    return () => {
      active = false
    }
  }, [player, videoUri])

  return (
    <View style={styles.card}>
      <VideoView
        player={player}
        style={styles.video}
        contentFit="contain"
        nativeControls={false}
        playsInline
      />
      <View style={styles.metaRow}>
        <Text style={styles.title}>{exercise.name}</Text>
        <Text style={styles.badge}>
          {fromCache ? "Offline cache" : "Streaming / cached"}
        </Text>
      </View>
      <Text style={styles.subtitle}>
        {exercise.primaryMuscles.join(", ")} |{" "}
        {exercise.equipment.join(", ") || "Bodyweight"}
      </Text>
    </View>
  )
}

const styles = StyleSheet.create({
  card: {
    borderRadius: 12,
    padding: 12,
    backgroundColor: "#FFFFFF",
    borderWidth: 1,
    borderColor: "#E2E8F0",
  },
  video: {
    width: "100%",
    aspectRatio: 16 / 9,
    borderRadius: 8,
    backgroundColor: "#0F172A",
  },
  metaRow: {
    flexDirection: "row",
    justifyContent: "space-between",
    alignItems: "center",
    marginTop: 10,
    gap: 8,
  },
  title: {
    fontSize: 16,
    fontWeight: "700",
    color: "#0F172A",
    flexShrink: 1,
  },
  badge: {
    fontSize: 12,
    fontWeight: "600",
    color: "#1D4ED8",
  },
  subtitle: {
    fontSize: 13,
    color: "#475569",
    marginTop: 4,
  },
})
```

### 3. Wire the Interactive Muscle Picker and Workout Screen

Create `app/screens/WorkoutPlayerScreen.tsx`. It fetches the keyless catalog with `fetchCatalog()`, renders the interactive `MuscleMap` from `@movekit-dev/muscle-map/native` to filter exercises on tap, highlights the active exercise's primary and secondary muscles via `getExerciseHighlights`, and prefetches the next three exercises into `Paths.cache`.

```tsx
// app/screens/WorkoutPlayerScreen.tsx
import { useEffect, useMemo, useState } from "react"
import {
  ActivityIndicator,
  FlatList,
  Pressable,
  StyleSheet,
  Text,
  View,
} from "react-native"
import { fetchCatalog, type CatalogExercise } from "movekit"
import { MuscleMap, type MuscleGroup } from "@movekit-dev/muscle-map/native"
import {
  filterExercisesByMuscle,
  getExerciseHighlights,
} from "@movekit-dev/muscle-map/movekit"

import { LoopingExerciseCard } from "../components/LoopingExerciseCard"
import {
  getOrCacheExerciseVideo,
  prefetchExerciseVideos,
  type CachedClip,
} from "../services/videoCache"

export function WorkoutPlayerScreen() {
  const [exercises, setExercises] = useState<CatalogExercise[]>([])
  const [selectedMuscle, setSelectedMuscle] = useState<MuscleGroup>("Chest")
  const [activeExercise, setActiveExercise] = useState<CatalogExercise | null>(null)
  const [clip, setClip] = useState<CachedClip | null>(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    let mounted = true
    fetchCatalog()
      .then((catalog) => {
        if (!mounted) return
        setExercises(catalog.exercises)
        const initial = filterExercisesByMuscle(catalog.exercises, ["Chest"])[0]
        setActiveExercise(initial ?? catalog.exercises[0] ?? null)
      })
      .finally(() => {
        if (mounted) setLoading(false)
      })
    return () => {
      mounted = false
    }
  }, [])

  const filtered = useMemo(
    () => filterExercisesByMuscle(exercises, [selectedMuscle]).slice(0, 12),
    [exercises, selectedMuscle],
  )

  useEffect(() => {
    if (filtered.length === 0) return
    prefetchExerciseVideos(filtered.slice(0, 3)).catch(() => {})
  }, [filtered])

  useEffect(() => {
    if (!activeExercise) return
    let cancelled = false
    getOrCacheExerciseVideo(activeExercise.slug, activeExercise.preview)
      .then((resolved) => {
        if (!cancelled) setClip(resolved)
      })
      .catch(() => {
        if (!cancelled) {
          setClip({ uri: activeExercise.preview, fromCache: false, bytes: null })
        }
      })
    return () => {
      cancelled = true
    }
  }, [activeExercise])

  const highlighted = useMemo(
    () => (activeExercise ? getExerciseHighlights(activeExercise) : {}),
    [activeExercise],
  )

  if (loading) {
    return (
      <View style={styles.centered}>
        <ActivityIndicator size="large" />
      </View>
    )
  }

  return (
    <View style={styles.container}>
      {activeExercise && clip ? (
        <LoopingExerciseCard
          exercise={activeExercise}
          videoUri={clip.uri}
          fromCache={clip.fromCache}
        />
      ) : null}

      <View style={styles.mapContainer}>
        <MuscleMap
          view="both"
          selected={selectedMuscle}
          highlighted={highlighted}
          width={120}
          showLabels
          onMusclePress={(muscle) => {
            setSelectedMuscle(muscle)
            const firstMatch = filterExercisesByMuscle(exercises, [muscle])[0]
            if (firstMatch) setActiveExercise(firstMatch)
          }}
        />
      </View>

      <FlatList
        data={filtered}
        keyExtractor={(item) => item.id}
        contentContainerStyle={styles.list}
        renderItem={({ item }) => (
          <Pressable
            onPress={() => setActiveExercise(item)}
            style={[
              styles.row,
              activeExercise?.id === item.id && styles.rowActive,
            ]}
          >
            <Text style={styles.rowText}>{item.name}</Text>
          </Pressable>
        )}
      />
    </View>
  )
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16, gap: 12, backgroundColor: "#F8FAFC" },
  centered: { flex: 1, alignItems: "center", justifyContent: "center" },
  mapContainer: { alignItems: "center", paddingVertical: 4 },
  list: { gap: 8, paddingBottom: 16 },
  row: {
    padding: 12,
    borderRadius: 10,
    backgroundColor: "#FFFFFF",
    borderWidth: 1,
    borderColor: "#E2E8F0",
  },
  rowActive: { borderColor: "#2563EB", backgroundColor: "#EFF6FF" },
  rowText: { fontSize: 15, fontWeight: "600", color: "#0F172A" },
})
```

### 4. Register the Screen in Your Ignite Navigator

Add `WorkoutPlayerScreen` to `app/navigators/AppNavigator.tsx` like any other Ignite screen, and optionally expose a "Clear Video Cache" button in your Settings screen wired to `clearWorkoutVideoCache()`.

## Production Considerations

- **Cache eviction**: Files in `Paths.cache` can be purged by iOS or Android when storage runs low, which fits workout clips well. For guaranteed offline packs (such as a saved 4-week program), store pinned clips in `Paths.document` instead and track a cache budget.
- **Audio mixing**: Keep `player.muted = true` so exercise loops never interrupt Spotify, Apple Music, or podcasts playing in the background. On iOS and Android, you can also set `player.audioMixingMode = "mixWithOthers"`.
- **Single player reuse**: Never mount one `VideoView` per row inside a long `FlatList`. Show static WebP poster thumbnails in lists and mount one `VideoView` for the active exercise card.

## Resources

- [Expo Video documentation](https://docs.expo.dev/versions/latest/sdk/video/)
- [Expo FileSystem documentation](https://docs.expo.dev/versions/latest/sdk/filesystem/)
- [MoveKit public exercise catalog and SDK](https://movekit.com/docs)
- [`@movekit-dev/muscle-map` package](https://www.npmjs.com/package/@movekit-dev/muscle-map)
