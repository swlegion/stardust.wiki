TTS grants limited direct access to some Unity components of game objects. The [documentation](https://api.tabletopsimulator.com/component/) for this feature is far from complete. Below are the components and associated vars that we have been able to extract so far. This is not a complete list, and will be updated as more are discovered.

### Vars for Transform
Var Name | Type
--- | ---
position | UnityEngine.Vector3
localPosition | UnityEngine.Vector3
eulerAngles | UnityEngine.Vector3
localEulerAngles | UnityEngine.Vector3
right | UnityEngine.Vector3
up | UnityEngine.Vector3
forward | UnityEngine.Vector3
localScale | UnityEngine.Vector3
childCount | System.Int32
lossyScale | UnityEngine.Vector3
hasChanged | System.Boolean
hierarchyCapacity | System.Int32
hierarchyCount | System.Int32

### Vars for MeshFilter
None

### Vars for MeshRenderer
Var Name | Type
--- | ---
subMeshStartIndex | System.Int32
castShadows | System.Boolean
motionVectors | System.Boolean
useLightProbes | System.Boolean
enabled | System.Boolean
isVisible | System.Boolean
receiveShadows | System.Boolean
rendererPriority | System.Int32
sortingLayerID | System.Int32
sortingOrder | System.Int32
allowOcclusionWhenDynamic | System.Boolean
isPartOfStaticBatch | System.Boolean
lightmapIndex | System.Int32
realtimeLightmapIndex | System.Int32

### Vars for Rigidbody
Var Name | Type
--- | ---
velocity | UnityEngine.Vector3
angularVelocity | UnityEngine.Vector3
drag | System.Single
angularDrag | System.Single
mass | System.Single
useGravity | System.Boolean
maxDepenetrationVelocity | System.Single
isKinematic | System.Boolean
freezeRotation | System.Boolean
centerOfMass | UnityEngine.Vector3
worldCenterOfMass | UnityEngine.Vector3
inertiaTensor | UnityEngine.Vector3
detectCollisions | System.Boolean
position | UnityEngine.Vector3
solverIterations | System.Int32
sleepThreshold | System.Single
maxAngularVelocity | System.Single
solverVelocityIterations | System.Int32
sleepVelocity | System.Single
sleepAngularVelocity | System.Single
useConeFriction | System.Boolean
solverIterationCount | System.Int32
solverVelocityIterationCount | System.Int32

### Vars for AudioSource
Var Name | Type
--- | ---
volume | System.Single
pitch | System.Single
time | System.Single
timeSamples | System.Int32
isPlaying | System.Boolean
isVirtual | System.Boolean
loop | System.Boolean
ignoreListenerVolume | System.Boolean
playOnAwake | System.Boolean
ignoreListenerPause | System.Boolean
panStereo | System.Single
spatialBlend | System.Single
spatialize | System.Boolean
spatializePostEffects | System.Boolean
reverbZoneMix | System.Single
bypassEffects | System.Boolean
bypassListenerEffects | System.Boolean
bypassReverbZones | System.Boolean
dopplerLevel | System.Single
spread | System.Single
priority | System.Int32
mute | System.Boolean
minDistance | System.Single
maxDistance | System.Single
minVolume | System.Single
maxVolume | System.Single
rolloffFactor | System.Single
enabled | System.Boolean
isActiveAndEnabled | System.Boolean

### Vars for MeshCollider
Var Name | Type
--- | ---
convex | System.Boolean
inflateMesh | System.Boolean
skinWidth | System.Single
smoothSphereCollisions | System.Boolean
enabled | System.Boolean
isTrigger | System.Boolean
contactOffset | System.Single

### Vars for ParticleSystem
Var Name | Type
--- | ---
startDelay | System.Single
loop | System.Boolean
playOnAwake | System.Boolean
duration | System.Single
playbackSpeed | System.Single
enableEmission | System.Boolean
emissionRate | System.Single
startSpeed | System.Single
startSize | System.Single
startColor | UnityEngine.Color
startRotation | System.Single
startRotation3D | UnityEngine.Vector3
startLifetime | System.Single
gravityModifier | System.Single
maxParticles | System.Int32
automaticCullingEnabled | System.Boolean
isPlaying | System.Boolean
isEmitting | System.Boolean
isStopped | System.Boolean
isPaused | System.Boolean
particleCount | System.Int32
time | System.Single
useAutoRandomSeed | System.Boolean
proceduralSimulationSupported | System.Boolean

### Vars for ParticleSystemRenderer
Var Name | Type
--- | ---
lengthScale | System.Single
velocityScale | System.Single
cameraVelocityScale | System.Single
normalDirection | System.Single
shadowBias | System.Single
sortingFudge | System.Single
minParticleSize | System.Single
maxParticleSize | System.Single
pivot | UnityEngine.Vector3
flip | UnityEngine.Vector3
enableGPUInstancing | System.Boolean
allowRoll | System.Boolean
meshCount | System.Int32
activeVertexStreamsCount | System.Int32
castShadows | System.Boolean
motionVectors | System.Boolean
useLightProbes | System.Boolean
enabled | System.Boolean
isVisible | System.Boolean
receiveShadows | System.Boolean
rendererPriority | System.Int32
sortingLayerID | System.Int32
sortingOrder | System.Int32
allowOcclusionWhenDynamic | System.Boolean
isPartOfStaticBatch | System.Boolean
lightmapIndex | System.Int32
realtimeLightmapIndex | System.Int32