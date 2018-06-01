'''Environment'''

An environment is used to add characters, objects and animatable objects into a scene. This environment creates a tree of the scene, where characters and objects are leaves containing nodes. Because this tree is compatible with computer graphics standards, we can use this environment in different graphics engine like Ogre3D or Unity3D.

An object have 3 nodes for the direction, the rotation and the scale.

TreeNode :
<source>
    /**
    * @param XYZ for the direction, scale, rotation
    */
    public TreeNode(float x, float y, float z,
                    float ox, float oy, float oz, float ow,
                    float sx, float sy, float sz
                    ) {
        this.children = new ArrayList<Node>();
        position = new Vec3f(x, y, z);
        orientation = new Quaternion(ox, oy,  oz, ow);
        scale = new Vec3f(sx, sy , sz);
    }
</source>

Class diagram

[[http://greta.isir.upmc.fr/images/4/40/Environment_1.png|100%]]

Class diagram

[[http://greta.isir.upmc.fr/images/a/a8/Environment_2.png|100%]]
