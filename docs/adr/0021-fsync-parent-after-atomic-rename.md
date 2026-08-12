---
status: proposed
---

# atomic rename 뒤 부모 디렉터리를 fsync한다

shipping freeze, export publish, `deck.json` pointer 갱신과 workspace restore의 durable replace는 파일 fsync만으로 완료하지 않는다. 새 파일과 staging directory를 fsync하고 atomic rename한 뒤 destination parent directory를 fsync한다. 그래야 process crash뿐 아니라 system crash 뒤에도 directory entry가 영속화됐다고 주장할 수 있다.

구체적인 순서와 지원 플랫폼은 `docs/atomic-shipping.md`의 durability primitive를 따른다. directory fsync를 지원하지 않는 filesystem에서는 crash-safe 모드를 제공하지 않는다.
