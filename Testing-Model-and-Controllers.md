## Shoulda Matchers

**ActiveModel matchers**
* allow_value tests that an attribute is valid or invalid if set to one or more values. (Aliased as #allow_values.)
* have_secure_password tests usage of has_secure_password.
* validate_absence_of tests usage of validates_absence_of.
* validate_acceptance_of tests usage of validates_acceptance_of.
* validate_confirmation_of tests usage of validates_confirmation_of.
* validate_exclusion_of tests usage of validates_exclusion_of.
* validate_inclusion_of tests usage of validates_inclusion_of.
* validate_length_of tests usage of validates_length_of.
* validate_numericality_of tests usage of validates_numericality_of.
* validate_presence_of tests usage of validates_presence_of.

**ActiveRecord matchers**
* accept_nested_attributes_for tests usage of the accepts_nested_attributes_for macro.
* belong_to tests your belongs_to associations.
* define_enum_for tests usage of the enum macro.
* have_and_belong_to_many tests your has_and_belongs_to_many associations.
* have_db_column tests that the table that backs your model has a specific column.
* have_db_index tests that the table that backs your model has an index on a specific column.
* have_many tests your has_many associations.
* have_one tests your has_one associations.
* have_readonly_attribute tests usage of the attr_readonly macro.
* serialize tests usage of the serialize macro.
* validate_uniqueness_of tests usage of validates_uniqueness_of.

**ActionController matchers**
* filter_param tests parameter filtering configuration.
* permit tests that an action places a restriction on the params hash.
* redirect_to tests that an action redirects to a certain location.
* render_template tests that an action renders a template.
* render_with_layout tests that an action is rendered with a certain layout.
* rescue_from tests usage of the rescue_from macro.
* respond_with tests that an action responds with a certain status code.
* route tests your routes.
* set_session makes assertions on the session hash.
* set_flash makes assertions on the flash hash.
* use_after_action tests that an after_action callback is defined in your controller.
* use_around_action tests that an around_action callback is defined in your controller.
* use_before_action tests that a before_action callback is defined in your controller.

**Independent matchers**
* delegate_method tests that an object forwards messages to other, internal objects by way of delegation.

