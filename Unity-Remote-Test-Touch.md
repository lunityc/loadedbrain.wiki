### [Unity Remote Test Touch](https://github.com/lunityc/loadedbrain/tree/master/UnityRemoteTestTouch)

Tested Unity Remote 4 with Unity 5 on a Samsung Galaxy Note 4 running Android 5.01.

Continues Unity Remote Test which displays the time on the screen as a simple test. In addition, this build responds to touch taps on the screen with a small explosion of stars, multi-touch swiping gestures with rainbow trails, and pinching to control the emission rate of a particle vortex.

To add these features, I followed the "Unity and touch controls" Tutorial at 

        pixelnest.io/tutorials/unity-touch-controls 

They provided some prefab parameters and the following scripts. However, the code below didn't work for me out of the box. The particle effects were rebellious against positioning, the vortex in particular. I had to attach the particle system to a game object in order to instantiate it in a spherical shape where I wanted it, otherwise the effect would leave an interpolated trail from the transform origin to the touch position. Then retrieve the child component to dynamically change the emission rate. You can compare my versions [TouchEffects](https://github.com/lunityc/loadedbrain/blob/master/UnityRemoteTestTouch/Assets/script/TouchEffects.cs) and [TouchControl](https://github.com/lunityc/loadedbrain/blob/master/UnityRemoteTestTouch/Assets/script/TouchControl.cs) to their originals below.

### SpecialEffectsScript (TouchEffects)

		using UnityEngine;

		/// <summary>
		/// Helper class to handle particles effects
		/// </summary>
		public class SpecialEffectsScript : MonoBehaviour
		{
		  private static SpecialEffectsScript instance;

		  // Prefabs
		  public ParticleSystem explosionEffect, vortexEffect;
		  public GameObject trailPrefab;

		  void Awake()
		  {
			instance = this;
		  }

		  void Start()
		  {
			// Check prefabs
			if (explosionEffect == null)
			  Debug.LogError("Missing Explosion Effect!");
			if (vortexEffect == null)
			  Debug.LogError("Missing Vortex Effect!");
			if (trailPrefab == null)
			  Debug.LogError("Missing Trail Prefab!");
		  }

		  /// <summary>
		  /// Create an explosion at the given position
		  /// </summary>
		  /// <param name="position"></param>
		  public static ParticleSystem MakeExplosion(Vector3 position)
		  {
			if (instance == null)
			{
			  Debug.LogError("There is no SpecialEffectsScript in the scene!");
			  return null;
			}

			ParticleSystem effect = Instantiate(instance.explosionEffect) as ParticleSystem;
			effect.transform.position = position;

			// Program destruction at the end of the effect
			Destroy(effect.gameObject, effect.duration);

			return effect;
		  }

		  /// <summary>
		  /// Create a particle vortex at the given position
		  /// </summary>
		  /// <param name="position"></param>
		  public static ParticleSystem MakeVortex(Vector3 position)
		  {
			if (instance == null)
			{
			  Debug.LogError("There is no SpecialEffectsScript in the scene!");
			  return null;
			}

			ParticleSystem effect = Instantiate(instance.vortexEffect) as ParticleSystem;
			effect.transform.position = position;

			return effect;
		  }

		  /// <summary>
		  /// Create a new trail at the given position
		  /// </summary>
		  /// <param name="position"></param>
		  /// <returns></returns>
		  public static GameObject MakeTrail(Vector3 position)
		  {
			if (instance == null)
			{
			  Debug.LogError("There is no SpecialEffectsScript in the scene!");
			  return null;
			}

			GameObject trail = Instantiate(instance.trailPrefab) as GameObject;
			trail.transform.position = position;

			return trail;
		  }
		}

### GameScript (TouchControl)

		using System.Collections.Generic;
		using UnityEngine;

		public class GameScript : MonoBehaviour
		{
		  private Dictionary<int, GameObject> trails = new Dictionary<int, GameObject>();
		  private Touch pinchFinger1, pinchFinger2;
		  private ParticleSystem vortex;

		  void Update()
		  {
			// -- Pinch
			// ------------------------------------------------
			// Works only with two fingers
			if (Input.touchCount == 2)
			{
			  var finger1 = Input.GetTouch(0);
			  var finger2 = Input.GetTouch(1);

			  if (finger1.phase == TouchPhase.Began && finger2.phase == TouchPhase.Began)
			  {
				this.pinchFinger1 = finger1;
				this.pinchFinger2 = finger2;
			  }

			  // On move, update
			  if (finger1.phase == TouchPhase.Moved || finger2.phase == TouchPhase.Moved)
			  {
				float baseDistance = Vector2.Distance(this.pinchFinger1.position, this.pinchFinger2.position);
				float currentDistance = Vector2.Distance(finger1.position, finger2.position);

				// Purcent
				float currentDistancePurcent = currentDistance / baseDistance;

				// Create an effect between the fingers if it doesn't exists
				if (vortex == null)
				{
				  Vector3 finger1position = Camera.main.ScreenToWorldPoint(this.pinchFinger1.position);
				  Vector3 finger2position = Camera.main.ScreenToWorldPoint(this.pinchFinger2.position);

				  // Find the center between the two fingers
				  Vector3 vortexPosition = Vector3.Lerp(finger1position, finger2position, 0.5f);
				  vortex = SpecialEffectsScript.MakeVortex(vortexPosition);
				}

				// Take the base scale and make it smaller/bigger
				vortex.transform.localScale = Vector3.one * (currentDistancePurcent * 1.5f);
			  }
			}
			else
			{
			  // Pinch release ?
			  if (vortex != null)
			  {
				// Create explosions!!!!!!!!!!!
				for (int i = 0; i < 10; i++)
				{
				  var explosion = SpecialEffectsScript.MakeExplosion(vortex.transform.position);
				  explosion.transform.localScale = vortex.transform.localScale;
				}

				// Destroy vortex
				Destroy(vortex.gameObject);
			  }

			  // Look for all fingers
			  for (int i = 0; i < Input.touchCount; i++)
			  {
				Touch touch = Input.GetTouch(i);

				// -- Tap: quick touch & release
				// ------------------------------------------------
				if (touch.phase == TouchPhase.Ended && touch.tapCount == 1)
				{
				  // Touch are screens location. Convert to world
				  Vector3 position = Camera.main.ScreenToWorldPoint(touch.position);

				  // Effect for feedback
				  SpecialEffectsScript.MakeExplosion((position));
				}
				else
				{
				  // -- Drag
				  // ------------------------------------------------
				  if (touch.phase == TouchPhase.Began)
				  {
					// Store this new value
					if (trails.ContainsKey(i) == false)
					{
					  Vector3 position = Camera.main.ScreenToWorldPoint(touch.position);
					  position.z = 0; // Make sure the trail is visible

					  GameObject trail = SpecialEffectsScript.MakeTrail(position);

					  if (trail != null)
					  {
						Debug.Log(trail);
						trails.Add(i, trail);
					  }
					}
				  }
				  else if (touch.phase == TouchPhase.Moved)
				  {
					// Move the trail
					if (trails.ContainsKey(i))
					{
					  GameObject trail = trails[i];

					  Camera.main.ScreenToWorldPoint(touch.position);
					  Vector3 position = Camera.main.ScreenToWorldPoint(touch.position);
					  position.z = 0; // Make sure the trail is visible

					  trail.transform.position = position;
					}
				  }
				  else if (touch.phase == TouchPhase.Ended)
				  {
					// Clear known trails
					if (trails.ContainsKey(i))
					{
					  GameObject trail = trails[i];

					  // Let the trail fade out
					  Destroy(trail, trail.GetComponent<TrailRenderer>().time);
					  trails.Remove(i);
					}
				  }
				}
			  }
			}
		  }
		}